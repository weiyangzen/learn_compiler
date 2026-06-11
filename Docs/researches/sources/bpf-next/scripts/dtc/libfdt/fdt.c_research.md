# Research: sources/bpf-next/scripts/dtc/libfdt/fdt.c

Source group: `group-004184-1744bc0b8453`
Grouped report: `Docs/researches/groups/group-004184-1744bc0b8453_research.md`

## `sources/bpf-next/scripts/dtc/libfdt/fdt.c`
- Purpose: core low-level libfdt routines for header sanity checks, tag walking, pointer bounds checks, and basic movement/copy of flattened trees.
- Important symbols/config: `fdt_ro_probe_()` validates magic/version/alignment; `fdt_header_size_()` and `fdt_check_header()` enforce layout invariants; `fdt_next_tag()` is the fundamental structure-block parser.
- Dependencies/integration: depends on `libfdt_env.h`, public `fdt.h`/`libfdt.h`, and internal helpers/macros like `can_assume()` and `fdt_offset_ptr_()`.
- Risks: many paths are optimized by `can_assume(...)` compile-time assumptions, so misuse with untrusted buffers can be dangerous if assumptions are wrong; arithmetic overflow guards are deliberate and central.
- Study notes: `fdt_move()` is a bounded `memmove` wrapper after validation, and `fdt_next_node()` builds on `fdt_next_tag()` to walk tree structure/depth.
