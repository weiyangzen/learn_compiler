# Research: sources/bpf-next/arch/mips/kernel/cevt-bcm1480.c

Source group: `group-000786-6ece70396f32`
Grouped report: `Docs/researches/groups/group-000786-6ece70396f32_research.md`

## `sources/bpf-next/arch/mips/kernel/cevt-bcm1480.c`
- Purpose: BCM1480 per-CPU timer clockevent driver.
- Important symbols: `sibyte_set_periodic`, `sibyte_shutdown`, `sibyte_next_event`, `sibyte_counter_handler`, per-CPU `sibyte_hpt_clockevent`, `sb1480_clockevent_init`.
- Dependencies/integration: uses SiByte/Broadcom SCD timer registers, IRQ mapping/masking helpers, and Linux clockevents API.
- Risks/study notes: assumes four general-purpose timers max (`BUG_ON(cpu > 3)`); interrupt is remapped to IP4 explicitly.
