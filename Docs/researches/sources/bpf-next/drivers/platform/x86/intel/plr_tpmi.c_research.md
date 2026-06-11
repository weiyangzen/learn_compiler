# Research: sources/bpf-next/drivers/platform/x86/intel/plr_tpmi.c

Source group: `group-003085-52ffbf5d548d`
Grouped report: `Docs/researches/groups/group-003085-52ffbf5d548d_research.md`

## `sources/bpf-next/drivers/platform/x86/intel/plr_tpmi.c`
- Purpose: exposes TPMI Performance Limit Reasons per die/CPU via debugfs.
- Important symbols: mailbox offsets and `PLR_RUN_BUSY`, `plr_read_cpu_status()`, `plr_clear_cpu_status()`, `plr_status_show()`/write handler.
- Dependencies/integration: auxiliary TPMI device, shared TPMI platform data/resource APIs, debugfs, `tpmi_power_domains.h` and CPU/package topology.
- Risks/study notes: all CPU mailbox accesses are mutex-serialized per die; writing `0` to `status` clears both die-level and per-core PLR state; invalid-header dies are skipped.
