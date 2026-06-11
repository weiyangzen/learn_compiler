# Research: sources/bpf-next/drivers/net/wwan/iosm/iosm_ipc_imem.c

Source group: `group-002921-69f983e03bf1`
Grouped report: `Docs/researches/groups/group-002921-69f983e03bf1_research.md`

## `sources/bpf-next/drivers/net/wwan/iosm/iosm_ipc_imem.c`
- Purpose: core shared-memory/pipe state machine for the modem link: phase tracking, IRQ dispatch, timer-driven doorbell updates, channel lifecycle, runtime bring-up, and cleanup.
- Important symbols: phase helpers (`ipc_imem_phase_update`, `ipc_imem_phase_get_string`), IRQ pipeline (`ipc_imem_handle_irq`), runtime worker (`ipc_imem_run_state_worker`), channel open/close/allocation helpers, multiple hrtimer callbacks, `ipc_imem_init`/`ipc_imem_cleanup`.
- Dependencies/integration: central coordinator for MMIO, PCIe, protocol, mux, devlink, WWAN ports, trace/debugfs, and task queue code; downlink dispatch routes control traffic to devlink/trace/wwan and WWAN traffic to MUX decode.
- Risks: heavy concurrency across IRQ/taskqueue/workqueue/hrtimers; channel state and completion ordering are subtle, especially around `OFF_REQ`, runtime transition, and pending UL/DL drains; `ipc_imem_sys_devlink_close()` later mutates `nr_of_channels`, so call paths touching channel counts deserve scrutiny.
- Study notes: the key control flow is `ipc_imem_init -> ipc_imem_config -> phase/IPC init -> IRQ-driven RUN transition -> run_state_worker`; for bugs, read this file together with `protocol`, `imem_ops`, and `mux_codec`.
