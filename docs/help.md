scanpy 1.13.1-r1

Usage:
  Run a Python script for CPU analysis or inspect the upstream settings.
  taf-scanpy python analysis.py input.h5ad output.h5ad
  taf-scanpy scanpy settings
  taf-scanpy -- --help
  Use -- to send help to Scanpy, not to the wrapper.
  Use script files for multiline Python. Automatic command mode needs literal
  quotes around arguments with spaces, not just shell grouping:
  taf-scanpy python analysis.py "'input with spaces.h5ad'" "'output with spaces.h5ad'"

Inputs and outputs:
  Supply a Python script and local H5AD/10x/Matrix Market data as it requires.
  Scripts choose output H5AD, TSV/CSV and PNG/SVG/PDF or interactive HTML paths.
  Preview HTML: follow the short plot.py example in the README, run
  taf-scanpy python plot.py and open pca.html locally. No server or port.
  Existing output handling belongs to the script; choose a new output directory.

Dataset safety:
  Local scripts need no dataset setup. Fixed examples never download implicitly.
  Prepared data is read-only. Docker and Podman disable networking by default.

Prepare one fixed dataset:
  taf-scanpy scanpy-prepare-datasets --list-datasets
  taf-scanpy scanpy-prepare-datasets --dataset pbmc3k-raw --dry-run
  ROOT="$HOME/.local/share/taffish/datasets/scanpy"; mkdir -p "$ROOT"
  Choose one backend. For local import, omit the network flag.
  TAFFISH_CONTAINER_BACKEND=docker TAFFISH_SCANPY_ALLOW_NETWORK=1 \
    TAFFISH_SCANPY_DATASET_INSTALL_ROOT="$ROOT" taf-scanpy scanpy-prepare-datasets --dataset pbmc3k-raw
  TAFFISH_CONTAINER_BACKEND=podman TAFFISH_SCANPY_ALLOW_NETWORK=1 \
    TAFFISH_SCANPY_DATASET_INSTALL_ROOT="$ROOT" taf-scanpy scanpy-prepare-datasets --dataset pbmc3k-raw
  TAFFISH_CONTAINER_BACKEND=apptainer TAFFISH_SCANPY_ALLOW_NETWORK=1 \
    TAFFISH_SCANPY_DATASET_INSTALL_ROOT="$ROOT" taf-scanpy scanpy-prepare-datasets --dataset pbmc3k-raw
  Select one: burczynski06, pbmc3k-raw or pbmc3k-processed (Zarr ZIP, not H5AD).
  moignard15/paul15 need an independently authorized file under "$ROOT/imports":
  TAFFISH_SCANPY_DATASET_INSTALL_ROOT="$ROOT" taf-scanpy scanpy-prepare-datasets \
    --dataset moignard15 --source-file /dataset-install/imports/nbt.3154-S3.xlsx \
    --confirm-authorized-local-import

Find and share resources:
  The helper creates "$ROOT/1.13.1". Personal discovery uses
  ~/.local/share/taffish/datasets/scanpy/1.13.1; site discovery uses
  /usr/local/share/taffish/datasets/scanpy/1.13.1, then /opt/taffish/datasets/scanpy/1.13.1.
  For a shared installation, ask the administrator for read/traverse access.
  Host resource paths cannot contain whitespace, commas, colons or * ? [ ].
  Explicit override (same command on all backends):
  TAFFISH_CONTAINER_BACKEND=docker TAFFISH_SCANPY_DATASET_PATH=/host/version/root taf-scanpy scanpy settings
  TAFFISH_CONTAINER_BACKEND=podman TAFFISH_SCANPY_DATASET_PATH=/host/version/root taf-scanpy scanpy settings
  TAFFISH_CONTAINER_BACKEND=apptainer TAFFISH_SCANPY_DATASET_PATH=/host/version/root taf-scanpy scanpy settings
  TAFFISH_SCANPY_DATASET_AUTO_MOUNT=0 disables discovery and explicit root use.
  Missing/corrupt roots fail; they never silently trigger a replacement download.
  For a missing fixed member, prepare it first. Do not rename an old version root.

Verify or recover:
  TAFFISH_SCANPY_DATASET_AUTO_MOUNT=0 TAFFISH_SCANPY_DATASET_INSTALL_ROOT="$ROOT" \
    taf-scanpy scanpy-prepare-datasets --verify-only --dataset-root /dataset-install/1.13.1
  Keep any reported recovery directory. Review the source, then add --force to
  the same exact-member install command; disable auto-mount while repairing.
  Never remove another member or an old recovery directory to bypass a failure.

Explicit evolving online input:
  Only EBI accessions or legacy Visium: prefer a frozen local input instead.
  ONLINE_ROOT="$PWD/scanpy-unverified-downloads"; mkdir -p "$ONLINE_ROOT"
  unset TAFFISH_SCANPY_DATASET_PATH TAFFISH_SCANPY_DATASET_INSTALL_ROOT
  export TAFFISH_SCANPY_ALLOW_NETWORK=1 TAFFISH_SCANPY_ALLOW_UNVERIFIED_DOWNLOADS=1
  export TAFFISH_SCANPY_UNVERIFIED_DOWNLOAD_ROOT="$ONLINE_ROOT"
  TAFFISH_CONTAINER_BACKEND=docker taf-scanpy python online.py
  TAFFISH_CONTAINER_BACKEND=podman taf-scanpy python online.py
  TAFFISH_CONTAINER_BACKEND=apptainer taf-scanpy python online.py
  unset TAFFISH_SCANPY_ALLOW_NETWORK TAFFISH_SCANPY_ALLOW_UNVERIFIED_DOWNLOADS
  unset TAFFISH_SCANPY_UNVERIFIED_DOWNLOAD_ROOT
  No fixed checksum or uniform license: authorize and freeze results before reuse.

Immediate limits:
  Bundled examples need no helper. No GPU, loompy or interactive server.
  The Scanpy download policy is not an Apptainer-wide network firewall.
  Docker may create root-owned files. Check permissions before changing backend.

More help:
  https://github.com/taffish/scanpy
  https://scanpy.scverse.org/
  taf-scanpy --help       Show this help.
  taf-scanpy --version    Show the TAFFISH package version.
  taf-scanpy --compile    Print generated wrapper shell code.
