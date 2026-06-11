# Research: sources/binutils-gdb/gas/config/tc-m68hc11.h

Source group: `group-000186-9f7ff4a9cef5`
Grouped report: `Docs/researches/groups/group-000186-9f7ff4a9cef5_research.md`

## `sources/binutils-gdb/gas/config/tc-m68hc11.h`
- Header adapter for the 68HC11/68HC12 backend, exposing dynamic target selection to GAS.
- Uses backend functions for `TARGET_ARCH`, `TARGET_MACH`, `TARGET_FORMAT`, and `LISTING_HEADER`, because the target family is chosen at runtime from BFD defaults and `-m...` options.
- Declares big-endian output, MRI compatibility (`TC_M68K`, `NO_PSEUDO_DOT`), local numeric labels, DWARF line/address sizing overrides, and `.word` behavior.
- Wires relaxation and relocation policy through macros: custom relax table, custom `md_relax_frag` split for same-section vs cross-section handling, `TC_HANDLES_FX_DONE`, force-relocation hook, fix-adjustability hook, and ELF final processing/statistics hooks.
- `md_number_to_chars` is fixed to big-endian, while `md_operand(x)` is empty because this backend parses operands entirely inside `md_assemble`.
- Risks: significant backend behavior is hidden behind macro indirection, especially the custom relax dispatch and runtime-selected target identity.
