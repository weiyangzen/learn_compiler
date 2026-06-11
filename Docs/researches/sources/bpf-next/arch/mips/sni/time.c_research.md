# Research: sources/bpf-next/arch/mips/sni/time.c

Source group: `group-000798-49ddcce52682`
Grouped report: `Docs/researches/groups/group-000798-49ddcce52682_research.md`

## `sources/bpf-next/arch/mips/sni/time.c`
- Purpose/integration: SNI timer calibration and A20R periodic clockevent support.
- Key symbols/deps: A20R dual-counter programming in `a20r_set_periodic()`, `a20r_clockevent_device`, `a20r_interrupt()`, generic 8254 sampling via `dosample()` to compute `mips_hpt_frequency`, and `plat_time_init()` choosing A20R timer setup for specific boards before `setup_pit_timer()`.
- Risks/study notes: this code calibrates CPU count frequency by polling PIT channel 0 rather than using PIT interrupts, because comments say interrupt-driven use is buggy.
