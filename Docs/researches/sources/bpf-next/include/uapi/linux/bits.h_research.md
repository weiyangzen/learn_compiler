# Research: sources/bpf-next/include/uapi/linux/bits.h

Source group: `group-003866-f1fca787f443`
Grouped report: `Docs/researches/groups/group-003866-f1fca787f443_research.md`

## `sources/bpf-next/include/uapi/linux/bits.h`
Purpose: UAPI bitmask helper macros for generating contiguous masks.

Important symbols/configuration: `__GENMASK(h, l)`, `__GENMASK_ULL(h, l)`, and `__GENMASK_U128(h, l)`.

Dependencies/integration: Relies on macros/types not defined here: `_UL`, `_ULL`, `_BIT128`, `__BITS_PER_LONG`, and `__BITS_PER_LONG_LONG`. This is intended as a low-level helper included from richer bit-operation environments.

Risks: On its own it is incomplete; misuse without the expected supporting macros will fail or miscompile. Shift/mask generation is sensitive to invalid `h/l` ranges and underlying integer width.

Study notes: This is infrastructure, not a standalone API. When tracing uses, check which companion headers provide the width and literal helpers.
