# Research: sources/bpf-next/drivers/scsi/qlogicfas.c

Source group: `group-003272-024deba5fe21`
Grouped report: `Docs/researches/groups/group-003272-024deba5fe21_research.md`

## `sources/bpf-next/drivers/scsi/qlogicfas.c`
Purpose: top-level Linux SCSI host driver wrapper for ISA QLogic FAS408 cards. It probes configured I/O/IRQ pairs, allocates `Scsi_Host`, wires in callbacks from `qlogicfas408.c`, and manages module lifecycle.

Important symbols/configuration: `INT_TYPE` is fixed to `2` for active-high/totempole interrupts unless changed at compile time; module parameters `iobase[]` and `irq[]` support up to `MAX_QLOGICFAS` cards; `qlogicfas_driver_template` binds `info`, `queuecommand`, EH handlers, and BIOS geometry helpers from the shared FAS408 implementation.

Dependencies: depends directly on `qlogicfas408.h` and exported functions from `qlogicfas408.c`; uses SCSI midlayer APIs such as `scsi_host_alloc`, `scsi_add_host`, `scsi_scan_host`, `scsi_remove_host`; uses legacy resource APIs `request_region()` and `request_irq()`.

Integration role: thin bus-specific front-end for the shared chip logic. It turns per-card module parameters into registered SCSI hosts and keeps a private linked list in `cards` for unload.

Risks: detection is parameter-driven rather than broad auto-probe, so misconfiguration simply stops discovery; `qlogicfas_exit()` iterates `cards` while each release frees the current host/private area, so the loop advances through `priv->next` stored in memory being torn down, which is fragile; logging string in `qinfo` hard-codes driver version `0.46`, independent of module metadata.

Study notes: read this after `qlogicfas408.h` to understand what the private host data contains, then `qlogicfas408.c` for actual command execution.
