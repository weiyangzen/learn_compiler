# Research: sources/binutils-gdb/gprofng/src/CompCom.cc

Source group: `group-000464-3365febaddf6`
Grouped report: `Docs/researches/groups/group-000464-3365febaddf6_research.md`

## `sources/binutils-gdb/gprofng/src/CompCom.cc`
- Purpose: parses and formats compiler-commentary records stored in an ELF section.
- Important symbols: `compcom_open()` walks section payload records, validates sizes/alignment, matches a source file via callback, and initializes `msgs`, `params`, `strs`; `compcom_format()` decodes one message, consults metadata from `comp_com.c`, interprets typed parameters, optionally demangles names, and returns formatted text plus visibility.
- Dependencies: `Elf` wrapper for endian-safe field decoding and section access, `comp_com.h`/included `comp_com.c` for message catalogs and parameter schemas, `demangle.h`, `StringBuilder`, and `util` formatting helpers.
- Integration role: feeds annotated source/disassembly views with compiler-generated commentary tied to line numbers and instruction addresses.
- Risks: heavy pointer arithmetic over packed binary data; failures mostly return `0`/`NULL` with stderr warnings rather than structured diagnostics; parameter handling is varargs-fragile because integer parameters are cast through `char *`; memory ownership looks inconsistent (`delete demName` in one path vs `free()` elsewhere).
- Study notes: `ccm_vis_init`, `ccm_vis_index`, `ccm_num_params`, and related helpers come from the included generated commentary metadata, so behavior is table-driven rather than hardcoded per message.
