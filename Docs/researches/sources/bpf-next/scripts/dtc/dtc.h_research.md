# Research: sources/bpf-next/scripts/dtc/dtc.h

Source group: `group-004184-1744bc0b8453`
Grouped report: `Docs/researches/groups/group-004184-1744bc0b8453_research.md`

## `sources/bpf-next/scripts/dtc/dtc.h`
- Purpose: central API and data-model header for dtc, defining tree/data structures, globals, helper macros, and cross-module function declarations.
- Important symbols/config: `cell_t`, phandle format constants, `struct data`, `struct marker`, `struct property`, `struct node`, `struct reserve_info`, `struct dt_info`; traversal macros `for_each_property`, `for_each_child`, `for_each_label`.
- Dependencies/integration: includes `libfdt_env.h`, `fdt.h`, and local `util.h`; exported prototypes tie together parsing, flattening, checks, fixups, FS import, YAML, and source emission.
- Risks: many modules depend on shared mutable structs directly, so field semantics are part of the implicit ABI inside `scripts/dtc`; globals like `quiet` and `generate_symbols` are cross-cutting.
- Study notes: inline helpers like `phandle_is_valid()`, `dtb_ld*()`, `strends()`, and `ALIGN()` are foundational for parser/output code.
