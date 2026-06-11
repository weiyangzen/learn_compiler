# Research: sources/bpf-next/drivers/s390/net/ctcm_dbug.h

Source group: `group-003160-caa76fab36fc`
Grouped report: `Docs/researches/groups/group-003160-caa76fab36fc_research.md`

## `sources/bpf-next/drivers/s390/net/ctcm_dbug.h`
Purpose: CTCM debug abstraction macros and descriptor definitions. Important symbols/configuration: compile-time debug toggles (`do_debug*`), CTC debug levels, `enum ctcm_dbf_names`, `struct ctcm_dbf_info`, `strtail`, and convenience macros like `CTCM_DBF_TEXT`, `CTCM_DBF_HEX`, `CTCM_DBF_DEV_NAME`, `CTCMY_DBF_DEV`. Dependencies/integration: sits on top of `asm/debug.h` and expects CTC/MPC driver code to use the category-aware macros for uniform trace output. Risks/study notes: several macros rely on external symbols/macros such as `IS_MPCDEV(dev)` and valid `dev->name`, so include/use order matters.
