# Research: sources/bpf-next/arch/mips/dec/int-handler.S

Source group: `group-000770-5b784afb3a04`
Grouped report: `Docs/researches/groups/group-000770-5b784afb3a04_research.md`

## `sources/bpf-next/arch/mips/dec/int-handler.S`
- Purpose: low-level DECstation interrupt dispatch in assembly, prioritizing pending CPU and ASIC/controller interrupts and tail-calling machine-specific handlers.
- Important symbols: `plat_irq_dispatch`, dispatch labels `kn02_io_int`, `kn02xa_io_int`, `kn03_io_int`, `cpu_all_int`, `asic_all_int`, `asic_dma_int`, plus fallback stubs `dec_intr_unimplemented` and `asic_intr_unimplemented`.
- Dependencies/config: MIPS CP0 cause/status, DEC interrupt tables `cpu_mask_nr_tbl` / `asic_mask_nr_tbl`, IOASIC/KN0x address macros, optional FPU support.
- Integration role: this is the first-level interrupt arbiter before control reaches C handlers like `dec_irq_dispatch`.
- Risks: priority is encoded in tables and bit-search code; only one interrupt is handled per entry/return cycle by design; table misinitialization drops into panic stubs.
- Study notes: the file documents platform IRQ topologies extensively in comments, which is valuable for understanding why the dispatch paths differ across KN01/KN02/KN02XA/KN03 systems.
