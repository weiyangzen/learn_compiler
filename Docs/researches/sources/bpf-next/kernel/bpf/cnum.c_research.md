# Research: sources/bpf-next/kernel/bpf/cnum.c

Source group: `group-003901-5f14c9575b43`
Grouped report: `Docs/researches/groups/group-003901-5f14c9575b43_research.md`

## `sources/bpf-next/kernel/bpf/cnum.c`
- Purpose: concrete implementations that complement the template-generated circular-number range helpers for 32-bit and 64-bit cnums.
- Important symbols: repeated inclusion of `cnum_defs.h` with `T=32` and `T=64` instantiates both APIs; `cnum32_from_cnum64()` narrows a 64-bit cnum into 32-bit form, saturating size to `U32_MAX` when needed; `cnum64_cnum32_intersect()` tightens a 64-bit cnum using constraints on its low 32-bit truncation.
- Integration role: this file supplies the cross-width logic not expressible by the generic header template, especially the case where membership in a 32-bit circular range constrains a wider 64-bit value set.
- Risks/study notes: `cnum64_cnum32_intersect()` is heavily geometry-driven and depends on wraparound reasoning across `2^32` boundaries; empty-range checks happen first; some arithmetic intentionally relies on unsigned overflow semantics, called out in comments.
