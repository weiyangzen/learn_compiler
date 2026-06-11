# Research: sources/bpf-next/arch/sparc/kernel/power.c

Source group: `group-000890-4b9d8396e711`
Grouped report: `Docs/researches/groups/group-000890-4b9d8396e711_research.md`

## `sources/bpf-next/arch/sparc/kernel/power.c`
- Purpose: platform power-button/control driver that maps a power register and triggers orderly shutdown on button IRQs.
- Important symbols: `power_handler()` calls `orderly_poweroff(true)`; `has_button_interrupt()` requires both a non-`0xffffffff` IRQ and OF `button` property; `power_probe()` maps the first resource and requests the IRQ if present.
- Dependencies/config: OF match on node name `"power"`, platform `archdata.irqs[0]`, `of_ioremap()`, and reboot core.
- Integration role: built-in platform driver for power-button capable systems; mainly event-driven, with the mapped register currently only logged.
- Risks: `power_reg` is set but otherwise unused in this file; IRQ registration failure is logged but not fatal; status decoding is left as a `FIXME`.
- Study notes: this is a very small integration layer, so behavioral complexity likely lives in firmware/device semantics not shown here.
