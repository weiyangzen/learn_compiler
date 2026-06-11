# Research: sources/bpf-next/drivers/remoteproc/ti_k3_m4_remoteproc.c

Source group: `group-003137-195cb0233001`
Grouped report: `Docs/researches/groups/group-003137-195cb0233001_research.md`

## `sources/bpf-next/drivers/remoteproc/ti_k3_m4_remoteproc.c`
- TI K3 Cortex-M4 remoteproc driver, structurally similar to the DSP driver but without DSP-specific boot-address programming.
- Important symbols: `k3_m4_rproc_ops` wires K3 common prepare/start/stop/attach/detach/kick/DA translation/resource-table lookup; match data `am64_m4_data` defines `iram`/`dram` and 1 KiB boot alignment expectations.
- Dependencies: TI-SCI, reset control, reserved memory, mailbox, K3 common helpers, and firmware-name DT parsing.
- Integration role: determines remoteproc vs IPC-only mode via `ti_sci->is_on()`, requests mailbox, initializes memory views, then registers the instance with the common remoteproc core.
- Risks: recovery is also disabled here; because the ops table omits custom `.load/.parse_fw/.sanity_check`, behavior relies on defaults installed by `rproc_alloc_ops()` in core.
- Study notes: this file is the leanest example of a platform driver that mostly delegates platform mechanics to a shared helper layer.
