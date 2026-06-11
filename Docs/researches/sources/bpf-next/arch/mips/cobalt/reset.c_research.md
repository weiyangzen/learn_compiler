# Research: sources/bpf-next/arch/mips/cobalt/reset.c

Source group: `group-000770-5b784afb3a04`
Grouped report: `Docs/researches/groups/group-000770-5b784afb3a04_research.md`

## `sources/bpf-next/arch/mips/cobalt/reset.c`
- Purpose: machine halt/restart implementation plus a `"power-off"` LED trigger for visible shutdown indication.
- Important symbols: `power_off_led_trigger`, `cobalt_machine_halt`, `cobalt_machine_restart`, reset port `0x1c000000`, reset value `0x0f`.
- Dependencies/config: LED trigger framework, `cpu_wait`, raw MMIO write via `writeb`.
- Integration role: supplies machine hooks used by Cobalt setup code.
- Risks: restart assumes the magic write always works; halt is an infinite wait loop.
- Study notes: halt explicitly lights the power-off LED on RaQ before stopping CPUs.
