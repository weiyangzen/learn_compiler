# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/inc/ppinterrupt.h

Source group: `group-001592-4277573ad9c5`
Grouped report: `Docs/researches/groups/group-001592-4277573ad9c5_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/inc/ppinterrupt.h`
- Purpose: minimal interrupt callback contract for PowerPlay-specific interrupt handling.
- Important symbols: `amd_thermal_irq`, `irq_handler_func_t`, and `pp_interrupt_registration_info`.
- Dependencies: none beyond standard integer types expected from surrounding kernel headers.
- Integration role: lets PM code register per-source callbacks with context and interrupt-vector metadata.
- Risks: callback signature exposes raw `iv_entry` data and generic `void *context`, so correctness depends on caller-side interpretation and lifetime management.
