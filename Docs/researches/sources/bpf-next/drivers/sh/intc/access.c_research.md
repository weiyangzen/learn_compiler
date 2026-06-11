# Research: sources/bpf-next/drivers/sh/intc/access.c

Source group: `group-003284-ee5fe7a4b241`
Grouped report: `Docs/researches/groups/group-003284-ee5fe7a4b241_research.md`

## `sources/bpf-next/drivers/sh/intc/access.c`
- Purpose: register accessor layer for INTC/INTC2 hardware: physical-to-virtual register lookup, bitfield extraction/insertion, and size-specific read/write/modify helpers.
- Key symbols/config: `intc_phys_to_virt()`, `intc_get_reg()`, `intc_set_field_from_handle()`, `intc_get_field_from_handle()`; function-pointer tables `intc_reg_fns`, `intc_enable_fns`, `intc_disable_fns`, `intc_enable_noprio_fns`.
- Dependencies/integration: consumed throughout the INTC subsystem via encoded “handle” values from [`internals.h`](sources/bpf-next/drivers/sh/intc/internals.h).
- Risks: `intc_get_reg()` ends in `BUG()` if a register was not pre-registered; modify helpers only disable local IRQs, so correctness assumes that is sufficient for the target register access pattern.
- Study notes: the encoded-handle design is central: width/shift/mode/function/address index are all packed into one integer and decoded here.
