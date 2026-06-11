# Research: sources/bpf-next/arch/mips/dec/tc.c

Source group: `group-000771-bb92952b13b2`
Grouped report: `Docs/researches/groups/group-000771-bb92952b13b2_research.md`

## `sources/bpf-next/arch/mips/dec/tc.c`
Purpose: TURBOchannel helpers for safe slot access, bus description, and per-slot IRQ lookup. Key symbols: `tc_preadb()`, `tc_bus_get_info()`, `tc_device_get_irq()`. Dependencies/integration: uses REX `rex_gettcinfo()` / `rex_slot_address()`, global `dec_tc_bus`, `mips_machtype`, and `dec_interrupt[]`; consumed by the generic TC subsystem. Risks/study: DS5000/200 special-cases onboard devices as pseudo-slots 5 and 6; the DS5000/2X0 path intentionally falls through to set `num_tcslots`.
