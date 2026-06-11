# Research: sources/bpf-next/drivers/remoteproc/Kconfig

Source group: `group-003134-906e63c46c7f`
Grouped report: `Docs/researches/groups/group-003134-906e63c46c7f_research.md`

## `sources/bpf-next/drivers/remoteproc/Kconfig`
- Purpose: configuration menu for the remoteproc subsystem and its per-platform drivers.
- Key symbols/config: `REMOTEPROC` is the umbrella bool and selects `CRC32`, `FW_LOADER`, `VIRTIO`, and `WANT_DEV_COREDUMP`; `REMOTEPROC_CDEV` adds a userspace character device; vendor/platform options encode architecture constraints and helper selects, with hidden helper symbols such as `QCOM_PIL_INFO`, `QCOM_RPROC_COMMON`, `QCOM_Q6V5_COMMON`, and `ST_SLIM_REMOTEPROC`.
- Integration, risks, study notes: this file is the build-time dependency contract for `drivers/remoteproc/Makefile`; the Qualcomm entries have especially dense optional-dependency expressions (`X || X=n`) to permit broader build combinations, so tracing why a given object builds or not requires reading both this file and the Makefile together.
