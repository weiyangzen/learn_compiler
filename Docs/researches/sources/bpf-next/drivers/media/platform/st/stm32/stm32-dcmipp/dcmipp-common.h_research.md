# Research: sources/bpf-next/drivers/media/platform/st/stm32/stm32-dcmipp/dcmipp-common.h

Source group: `group-002216-76e4cbfd1847`
Grouped report: `Docs/researches/groups/group-002216-76e4cbfd1847_research.md`

## `sources/bpf-next/drivers/media/platform/st/stm32/stm32-dcmipp/dcmipp-common.h`
- Purpose: shared constants, helper APIs, MMIO debug wrappers, and the core `dcmipp_ent_device` abstraction for all DCMIPP entities.
- Important symbols: frame limits/default colorimetry macros, `dcmipp_colorimetry_clamp`, `struct dcmipp_ent_device`, registration helpers, and `reg_read/write/set/clear` wrappers that log MMIO access through `dev_dbg`.
- Dependencies: media device, V4L2 device/fwnode, interrupt types, slab allocation.
- Integration role: binds the DCMIPP pipeline together. The main core uses `handler`/`thread_fn` to fan out the shared IRQ across internal entities.
- Risks: macro-based register wrappers evaluate device members directly; callers must pass structures with `.dev` and `.regs`. The comment says `handler_ret` exists in `struct dcmipp_ent_device`, but that field is not actually present in the visible struct, while `dcmipp-core.c` uses it; that visible mismatch is a notable consistency risk in this subset.
- Study notes: the shared IRQ dispatch model and the colorimetry clamp macro are the two most important concepts here.
