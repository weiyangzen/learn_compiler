# Research: sources/bpf-next/sound/soc/sof/sof-client-ipc-flood-test.c

Source group: `group-004392-81467673ade5`
Grouped report: `Docs/researches/groups/group-004392-81467673ade5_research.md`

## `sources/bpf-next/sound/soc/sof/sof-client-ipc-flood-test.c`
- Purpose: auxiliary SOF client driver exposing debugfs-triggered IPC flood/performance tests.
- Important symbols/configuration: debugfs files `ipc_flood_count` and `ipc_flood_duration_ms`; `sof_debug_ipc_flood_test()` repeatedly sends `SOF_IPC_TEST_IPC_FLOOD` no-reply IPCs and records average/min/max round-trip times; test sizes are capped by `MAX_IPC_FLOOD_DURATION_MS` and `MAX_IPC_FLOOD_COUNT`.
- Dependencies/integration: uses `sof_client_*` helpers, runtime PM, auxiliary bus, and a per-client debugfs root; creates compatibility symlinks for instance 0.
- Risks: this intentionally stresses firmware/transport; measured timings include host-side overhead and PM/driver effects, not just DSP execution time.
- Study notes: good reference for how the SOF client auxiliary framework boots the DSP and transacts IPC without going through the main PCM/control paths.
