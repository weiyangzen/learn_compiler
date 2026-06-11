# Research: sources/bpf-next/arch/arm/mach-footbridge/ebsa285.c

Source group: `group-000698-d21abe143720`
Grouped report: `Docs/researches/groups/group-000698-d21abe143720_research.md`

## `sources/bpf-next/arch/arm/mach-footbridge/ebsa285.c`
- Purpose: EBSA285 machine descriptor plus optional LED class device registration.
- Important symbols: LED masks/state and callbacks under `CONFIG_NEW_LEDS`, `ebsa285_leds_init()`, `MACHINE_START(EBSA285, ...)`.
- Dependencies/integration/risk: LED logic maps XBus CS2 and uses inverse-on/off semantics; machine descriptor selects FootBridge timer path, so board behavior differs from NetWinder’s ISA timer choice.
