# Research: sources/bpf-next/drivers/hwtracing/coresight/coresight-tpda.h

Source group: `group-001904-52fab8b140af`
Grouped report: `Docs/researches/groups/group-001904-52fab8b140af_research.md`

## `sources/bpf-next/drivers/hwtracing/coresight/coresight-tpda.h`
- Purpose: TPDA register map, bitfields, driver-private structure, and macros for generating sysfs attributes.
- Important symbols: `TPDA_CR`, `TPDA_Pn_CR(n)`, `TPDA_SYNCR`, `TPDA_FLUSH_CR`; control bits like `TPDA_CR_ATID`, `TPDA_CR_FREQTS`, `TPDA_Pn_CR_CMBSIZE`, `TPDA_Pn_CR_DSBSIZE`; `struct tpda_drvdata`; `tpda_trig_sysfs_rw()` macro.
- Dependencies/integration: used directly by `coresight-tpda.c`; assumes CoreSight device model and Linux sysfs attribute conventions.
- Risks/study notes: `tpda_trig_sysfs_rw()` synthesizes static attribute objects via compound literals, a common kernel pattern but easy to misread. `TPDA_MAX_INPORTS` is defined here but not enforced in the visible code.
