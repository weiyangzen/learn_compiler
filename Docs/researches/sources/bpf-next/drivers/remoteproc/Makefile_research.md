# Research: sources/bpf-next/drivers/remoteproc/Makefile

Source group: `group-003134-906e63c46c7f`
Grouped report: `Docs/researches/groups/group-003134-906e63c46c7f_research.md`

## `sources/bpf-next/drivers/remoteproc/Makefile`
- Purpose: maps remoteproc Kconfig symbols to concrete objects and aggregates the common framework sources into `remoteproc.o`.
- Key symbols/config: `remoteproc-y` includes `remoteproc_core`, coredump, debugfs, sysfs, virtio, and ELF-loader pieces; several drivers are single-object mappings, while some are composites (`mtk_scp.o mtk_scp_ipi.o`, `qcom_wcnss_pil-y := qcom_wcnss.o qcom_wcnss_iris.o`, TI K3 drivers sharing `ti_k3_common.o`).
- Integration, risks, study notes: it is entirely declarative but important for ABI/build composition: enabling `CONFIG_REMOTEPROC` pulls the framework, `CONFIG_REMOTEPROC_CDEV` adds the cdev layer separately, and helper symbols from Kconfig directly control whether shared Qualcomm/TI support objects are linked.
