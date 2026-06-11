# Research: sources/bpf-next/drivers/hid/amd-sfh-hid/sfh1_1/amd_sfh_init.c

Source group: `group-001852-0c83abe64124`
Grouped report: `Docs/researches/groups/group-001852-0c83abe64124_research.md`

## `sources/bpf-next/drivers/hid/amd-sfh-hid/sfh1_1/amd_sfh_init.c`
Initialization and lifecycle management for SFH 1.1 platforms. It discovers sensors from shared-memory metadata, builds descriptor/report buffers, handles the special SRA sensor, starts/stops/toggles sensors with 1.1 command semantics, updates device capability flags, and wires suspend/resume/HPD policy for the newer interface. Important symbols: `amd_sfh1_1_init()`, `amd_sfh1_1_hid_client_init()`, `amd_sfh_toggle_hpd()`, and the local `amd_sfh_hid_client_deinit()`. Risks/study points: HPD is intentionally exempt from generic suspend/resume and controlled by sysfs policy, and the code relies on a 5-second firmware readiness delay set earlier in probe flow.
