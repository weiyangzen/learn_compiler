# Research: sources/bpf-next/drivers/hid/amd-sfh-hid/sfh1_1/amd_sfh_interface.c

Source group: `group-001852-0c83abe64124`
Grouped report: `Docs/researches/groups/group-001852-0c83abe64124_research.md`

## `sources/bpf-next/drivers/hid/amd-sfh-hid/sfh1_1/amd_sfh_interface.c`
Implements the SFH 1.1 mailbox protocol and exports user-facing sensor queries. `sfh_interface_init()` installs a 1.1-specific `amd_mp2_ops`, `amd_sfh_wait_response()` polls command completion, and `amd_get_sfh_info()` exposes HPD/ALS/SRA data through `amd-pmf-io` types using a global `emp2` pointer. Integration role is to bridge this driver to external consumers via `EXPORT_SYMBOL_GPL(amd_get_sfh_info)`. Risks/study points: the singleton `emp2` means the exported query path is effectively global, and returned availability depends on `dev_en` flags set during sensor init/toggle flow.
