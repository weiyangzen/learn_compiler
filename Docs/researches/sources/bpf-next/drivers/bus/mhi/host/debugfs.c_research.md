# Research: sources/bpf-next/drivers/bus/mhi/host/debugfs.c

Source group: `group-001077-4c09f40a1199`
Grouped report: `Docs/researches/groups/group-001077-4c09f40a1199_research.md`

## `sources/bpf-next/drivers/bus/mhi/host/debugfs.c`
- Purpose: debugfs instrumentation for host MHI controllers: state summaries, ring/channel dumps, device listing, register dumps, device-wake control, and timeout tuning.
- Important symbols: show/open pairs for `states`, `events`, `channels`, `devices`, `regdump`, `device_wake`, `timeout_ms`; lifecycle hooks `mhi_create_debugfs()`, `mhi_destroy_debugfs()`, `mhi_debugfs_init()/exit()`.
- Dependencies/integration: depends on host core internal structs, debugfs, seq_file, and controller access helpers like `mhi_get_mhi_state()`, `mhi_read_reg()`, `mhi_device_get_sync()`.
- Risks/study notes: most views require the device to be active and will return `-ENODEV` otherwise. `device_wake` and `timeout_ms` are writable operational controls, not just observability surfaces. The file is a good map of which controller fields are considered operationally important enough to inspect live.
