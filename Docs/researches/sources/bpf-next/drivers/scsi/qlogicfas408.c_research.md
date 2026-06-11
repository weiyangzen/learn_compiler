# Research: sources/bpf-next/drivers/scsi/qlogicfas408.c

Source group: `group-003272-024deba5fe21`
Grouped report: `Docs/researches/groups/group-003272-024deba5fe21_research.md`

## `sources/bpf-next/drivers/scsi/qlogicfas408.c`
Purpose: shared low-level chip logic for QLogic FAS408-family adapters, implementing register programming, pseudo-DMA transfers, interrupt handling, queuecommand, and error recovery.

Important symbols/configuration: `qlcfg5`..`qlcfgc` derive hardware register values from macros in `qlogicfas408.h`; `ql_zap()` resets chip/SCSI bus state; `ql_pdma()` implements PIO pseudo-DMA; `ql_wai()` is a watchdog-based polled wait; `ql_icmd()` programs a command; `ql_pcmd()` handles phase sequencing and completion; `qlogicfas408_queuecommand_lck()` serializes to a single in-flight command via `priv->qlcmd`.

Dependencies: tightly coupled to `qlogicfas408.h` macros like `REG0`, `REG1`, `WATCHDOG`, and compile-time tuning flags; depends on SCSI core helpers for command/result encoding and SG walking; exports symbols so multiple wrappers such as ISA/PCMCIA front-ends can reuse the implementation.

Integration role: this is the real hardware engine behind `qlogicfas.c`. The top-level host template callbacks point here, and the interrupt handler completes commands via `scsi_done()`.

Risks: comments already note non-terminating waits/layering issues; many hardware waits are busy loops with minimal timeout structure; only one command can be active at a time, so concurrency/scalability is intentionally minimal; `qlogicfas408_detect()` uses repeated XOR reads against the same register and is very hardware-specific; `qlogicfas408_host_reset()` assumes `cmd` is valid even though the comment says PCMCIA may call it with `cmd == NULL`, which is a concrete interface hazard visible in this file.

Study notes: trace command flow in order `queuecommand -> ql_icmd -> IRQ -> ql_pcmd -> scsi_done`. The exported helpers `setup`, `detect`, `disable_ints`, and `get_chip_type` are the bus wrapper touchpoints.
