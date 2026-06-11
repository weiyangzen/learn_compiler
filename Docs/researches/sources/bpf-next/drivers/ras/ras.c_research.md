# Research: sources/bpf-next/drivers/ras/ras.c

Source group: `group-003120-21dd095f94c5`
Grouped report: `Docs/researches/groups/group-003120-21dd095f94c5_research.md`

## `sources/bpf-next/drivers/ras/ras.c`
- Purpose: top-level RAS glue for tracepoints plus optional ATL decoder registration/dispatch when `CONFIG_AMD_ATL` is enabled.
- Important symbols: ATL registration hooks `amd_atl_register_decoder()`, `amd_atl_unregister_decoder()`, `amd_convert_umc_mca_addr_to_sys_addr()`; event logging helpers `log_non_standard_event()` and `log_arm_hw_error()`; `ras_init()` and boot-param parser `parse_ras_param()`.
- Dependencies: RAS tracepoints, CPER ARM structures, debugfs infrastructure, and optional ATL types/functions.
- Integration role: provides the exported indirection point that ATL registers into so higher-level code like FMPM can call a stable symbol without directly depending on ATL’s module internals.
- Risks: `amd_atl_umc_na_to_spa` is a global function pointer with minimal synchronization; comments explicitly assume it is effectively write-once except for testing. Without registration, callers get `-EINVAL`.
- Study notes: the ATL bridge here is deliberately small; most of this file is generic RAS initialization and tracepoint plumbing.
