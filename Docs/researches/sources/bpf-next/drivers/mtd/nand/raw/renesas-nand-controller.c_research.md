# Research: sources/bpf-next/drivers/mtd/nand/raw/renesas-nand-controller.c

Source group: `group-002343-d97f6f6def63`
Grouped report: `Docs/researches/groups/group-002343-d97f6f6def63_research.md`

## `sources/bpf-next/drivers/mtd/nand/raw/renesas-nand-controller.c`
- Purpose: Renesas/Evatronix NAND controller driver for R-Car Gen3 and RZ/N1 variants, supporting generic op execution plus optional host ECC with DMA or FIFO-based subpage access.
- Important symbols: `struct rnandc` owns regs, controller, DMA buffer, IRQ/polling completion, and chip list; `rnandc_exec_op()` directly assembles controller command/address/data sequences; `rnandc_hw_ecc_controller_init()` and the `read/write_*_hw_ecc()` functions implement page/subpage ECC I/O.
- Dependencies/integration: runtime-PM is required at probe; IRQ is optional with polling fallback; child NAND chips are discovered from DT `reg` arrays and can expose multiple chip selects per logical chip; timing setup derives register values from the external `eclk`.
- Risks/study notes: `rnandc_exec_op()` tracks phase ordering manually and declares a `delays` counter that never changes, so “more than one wait delay” validation is effectively dead; ECC correction reporting is approximate because the controller exposes page-level counts, not per-chunk details; BBT-in-OOB is deliberately disabled when flash BBTs are used because OOB bytes are not protected.
