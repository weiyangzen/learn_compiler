# Research: sources/bpf-next/drivers/platform/x86/intel/speed_select_if/isst_tpmi.c

Source group: `group-003087-96f5bdb6b06e`
Grouped report: `Docs/researches/groups/group-003087-96f5bdb6b06e_research.md`

## `sources/bpf-next/drivers/platform/x86/intel/speed_select_if/isst_tpmi.c`
Thin auxiliary-bus wrapper for TPMI-backed SST, delegating almost all logic to `isst_tpmi_core.c` through `tpmi_sst_init()`, `tpmi_sst_dev_add()`, suspend/resume, and removal helpers. Its role is purely integration with the Intel VSEC/TPMI enumeration model; risk is low here, but initialization/teardown correctness depends entirely on core reference counting.
