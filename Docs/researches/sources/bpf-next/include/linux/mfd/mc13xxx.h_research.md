# Research: sources/bpf-next/include/linux/mfd/mc13xxx.h

Source group: `group-003777-ce305b348a80`
Grouped report: `Docs/researches/groups/group-003777-ce305b348a80_research.md`

## `sources/bpf-next/include/linux/mfd/mc13xxx.h`
- Purpose: common API and shared platform-data contract for the MC13xxx PMIC family, including register I/O, IRQ management, ADC, regulators, LEDs, buttons, touchscreen, and codec wiring.
- Important symbols: opaque `struct mc13xxx`, lock/read/write/rmw helpers, IRQ request/mask/status API, ADC conversion API, generic IRQ numbers, regulator/LED/buttons/touch/codec platform-data structs, and many LED/ADC bitfield macros.
- Dependencies/integration: includes `linux/interrupt.h`; this is the family-level contract that chip-specific headers and drivers build on.
- Risks: the API is broad and mixes runtime accessors with board data; many macros encode register fields directly and assume caller knows which MC13xxx variant supports them.
- Study notes: this is the core header to read first for MC13783/MC13892 work because it defines the abstractions, shared IRQ namespace, and most exported entry points.
