# Research: sources/bpf-next/drivers/hwtracing/coresight/coresight-tpdm.h

Source group: `group-001904-52fab8b140af`
Grouped report: `Docs/researches/groups/group-001904-52fab8b140af_research.md`

## `sources/bpf-next/drivers/hwtracing/coresight/coresight-tpdm.h`
- Purpose: TPDM register definitions, dataset structures, sysfs attribute-generation macros, and helper predicates for TPDM/static-TPDM detection.
- Important symbols: CMB/DSB register blocks and control bits, dataset feature bits (`TPDM_PIDR0_DS_*`), edge-control packing macros (`EDCR_*`, `EDCMR_*`), `struct dsb_dataset`, `struct cmb_dataset`, `struct tpdm_drvdata`, and `coresight_device_is_tpdm()`.
- Dependencies/integration: consumed by both TPDM and TPDA drivers; relies on CoreSight subtype tagging to identify TPDM devices in graph walks.
- Risks/study notes: the dataset attribute macros drive most of the sysfs ABI. `coresight_is_static_tpdm()` is defined purely as “TPDM source with no MMIO base”, which is important for understanding the dual probe paths.
