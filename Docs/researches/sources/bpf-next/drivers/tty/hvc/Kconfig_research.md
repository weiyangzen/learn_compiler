# Research: sources/bpf-next/drivers/tty/hvc/Kconfig

Source group: `group-003372-22407aa47cf3`
Grouped report: `Docs/researches/groups/group-003372-22407aa47cf3_research.md`

## `sources/bpf-next/drivers/tty/hvc/Kconfig`
Purpose: configuration menu for generic hypervisor virtual console infrastructure and its back-end drivers.

Important symbols/configuration: `HVC_DRIVER` is the common core selected by back ends; `HVC_IRQ` is auxiliary IRQ support; platform options include `HVC_CONSOLE`, `HVC_OPAL`, `HVC_RTAS`, `HVC_IUCV`, `HVC_XEN`, `HVC_UDBG`, `HVC_DCC`, `HVC_RISCV_SBI`, and `HVCS`; several defaults are enabled on matching platforms (`HVC_OPAL`, `HVC_IUCV`, `HVC_XEN`, `HVC_XEN_FRONTEND`).

Dependencies: strongly platform-gated through `PPC_*`, `S390`, `XEN`, `ARM/ARM64`, `RISCV_SBI`, and related symbols. Many options `select HVC_DRIVER` and some also `select HVC_IRQ` or serial-console support.

Integration role: controls which hvc backend objects are built in `drivers/tty/hvc/Makefile`, and whether the generic hvc console infrastructure is present at all.

Risks: several options are debug/bring-up oriented (`HVC_UDBG`, `HVC_DCC`, `HVC_RISCV_SBI`) and can conflict with normal console expectations; `select`-driven infrastructure may be pulled in implicitly by platform configs.

Study notes: read alongside `hvc/Makefile` to map symbols to objects. The distinction between the generic core (`HVC_DRIVER`) and backend transports is central.
