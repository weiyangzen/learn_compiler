# Research: sources/bpf-next/drivers/gpu/drm/radeon/clearstate_si.h

Source group: `group-001776-096d25bf27a4`
Grouped report: `Docs/researches/groups/group-001776-096d25bf27a4_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/clearstate_si.h`
Purpose: static Southern Islands clear-state data for Radeon context registers. This is a table-only header that defines the default register image used for `SECT_CONTEXT` sections.

Important symbols/configuration:
- `si_SECT_CONTEXT_def_1` .. `si_SECT_CONTEXT_def_7`: contiguous register-default arrays, with comments naming each register and `HOLE` entries preserving sparse register address space.
- `si_SECT_CONTEXT_defs`: maps each array to a base register offset (`0x0000a000` etc.) and element count.
- `si_cs_data`: top-level section list, terminating with `{ NULL, SECT_NONE }`.

Dependencies and integration:
- Includes `clearstate_defs.h` for `struct cs_extent_def`, `struct cs_section_def`, and section identifiers.
- Likely consumed by command-stream clear-state initialization/validation code that replays default context state for SI GPUs.

Risks:
- Positional encoding is fragile: array order must exactly match hardware register ordering implied by each base offset.
- `HOLE` placeholders are semantically important; deleting or shifting them would corrupt later register mappings.
- Values are raw `u32` hardware encodings, so mistakes are silent and hardware-specific.

Study notes:
- Common defaults stand out: scissor BR defaults to `0x40004000`, Z max defaults to `0x3f800000` (float 1.0), masks are often all-ones, and many color/depth base registers initialize to zero.
- This file is ABI-like data, not logic; understanding consumers of `si_cs_data` is necessary to know when these defaults are emitted.
