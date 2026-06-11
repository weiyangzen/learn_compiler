# Research: sources/bpf-next/arch/mips/sgi-ip22/ip22-time.c

Source group: `group-000797-d915b358bea5`
Grouped report: `Docs/researches/groups/group-000797-d915b358bea5_research.md`

## `sources/bpf-next/arch/mips/sgi-ip22/ip22-time.c`
- Purpose: calibrates the r4k timer using the SGINT 8254-compatible counter and sets up platform timing.
- Key symbols: `dosample()`, `plat_time_init()`, `indy_8254timer_irq()`.
- Dependencies/integration: manipulates `sgint->tcword/tcnt2`, sets `mips_hpt_frequency`, and enables `setup_pit_timer()` on FullHouse.
- Risks/study notes: the code explicitly uses the 8254 block only for calibration because interrupt-driven use is buggy. The fallback 8254 IRQ handler treats unexpected timer interrupts as a serious problem and drops into PROM.
