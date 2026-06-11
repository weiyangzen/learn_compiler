# Research: sources/bpf-next/drivers/remoteproc/stm32_rproc.c

Source group: `group-003137-195cb0233001`
Grouped report: `Docs/researches/groups/group-003137-195cb0233001_research.md`

## `sources/bpf-next/drivers/remoteproc/stm32_rproc.c`
- STM32 M4 remoteproc driver supporting both remoteproc boot mode and IPC-only attach mode, with mailbox channels, syscon-mediated hold-boot/state control, reserved memories, watchdog crash IRQ, and optional SMC-based hold-boot handling.
- Important symbols: `stm32_rproc_prepare()` registers reserved-memory carveouts and coredump segments; `stm32_rproc_get_loaded_rsc_table()` fetches a live resource-table address from syscon and maps a fixed `RSC_TBL_SIZE`; `stm32_rproc_start()/attach()/detach()/stop()` implement platform state transitions.
- Dependencies: mailbox framework with per-channel workqueue deferral, reset control, syscon/regmap, reserved memory and `dma-ranges` parsing, optional ARM SMCCC, wake IRQ support, and core coredump APIs.
- Integration role: richer than the ST drivers above because it supports externally booted processors (`RPROC_DETACHED`), dynamic resource-table discovery from hardware, and explicit shutdown/detach mailbox messages to firmware.
- Risks: resource-table mapping assumes 1 KiB is enough; carveout registration depends on valid `dma-ranges` translations; stop/detach message payload strings (`"detach"`/`"stop"`) are firmware contract, not framework-standardized; the workqueue exists to avoid mailbox callback work under lock-sensitive contexts.
- Study notes: compare this driver’s attach path with `remoteproc_core.c`’s detach-specific table reset logic; this pair shows why `clean_table` exists.
