# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/fission-base.S

Source group: `group-000386-9df6f7e10a36`
Grouped report: `Docs/researches/groups/group-000386-9df6f7e10a36_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/fission-base.S`
Purpose: hand-massaged split-DWARF assembly fixture for GDB fission testing. Unlike the simple C source, this file explicitly constructs both executable code and the DWARF skeleton/DWO split.

Important symbols/configuration: defines real code for `func` and `main`, then emits `.debug_info.dwo` with the full compile unit and `.debug_info` skeleton CU with `DW_AT_GNU_dwo_name`, `DW_AT_GNU_dwo_id`, `DW_AT_GNU_addr_base`, and `DW_AT_GNU_ranges_base`. It also builds `.debug_abbrev`, `.debug_abbrev.dwo`, `.debug_gnu_pubnames`, `.debug_gnu_pubtypes`, `.debug_addr`, and `.debug_ranges`. The comments note intentional shifting of `.debug_addr` and `.debug_ranges` contents to test non-zero base offsets.

Dependencies: GNU assembler, DWARF4 split-debug conventions, GNU DWARF extensions, and a harness that likely substitutes or defines the `DWO` name placeholder used in `.asciz DWO`.

Integration role: this is the real fission test specimen. It verifies that GDB can follow from a skeleton CU in the main object to the corresponding DWO content, resolve indexed addresses/ranges, and use GNU pubnames/pubtypes metadata.

Risks: very format-sensitive. Any mistake in offsets, abbreviations, base calculations, or section pairing breaks the test in hard-to-diagnose ways. Hardcoded `/tmp/src/gdb/testsuite` paths and old GCC provenance also make it inherently synthetic and toolchain-specific.

Study notes: the most important parts are the relationship between `.debug_info` and `.debug_info.dwo`, the non-zero `.debug_addr0_begin`/`.debug_ranges0_begin` offsets, and the fact that `func` uses `DW_AT_ranges` while `main` uses indexed `DW_AT_low_pc`.
