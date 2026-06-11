# Research: sources/binutils-gdb/binutils/od-xcoff.c

Source group: `group-000161-3787209624bc`
Grouped report: `Docs/researches/groups/group-000161-3787209624bc_research.md`

## `sources/binutils-gdb/binutils/od-xcoff.c`
- Purpose: `objdump` private-format backend for XCOFF and AIX dumpx core files. It supports much richer subcommands than PE: headers, aux header, sections, symbols, relocs, line tables, loader, exception, type-check, traceback, TOC, and loader info from cores.
- Important symbols/configuration: `options[]` mirrors supported subcommands; `objdump_private_desc_xcoff` registers the backend. Translation tables (`f_flag_xlat`, `s_flag_xlat`, `sc_xlat`, `smtyp_xlat`, `smclas_xlat`, `rtype_xlat`) decode XCOFF enums and bitfields. `struct xcoff_dump` is the central scratch structure caching header metadata, simplified section headers, symbol table, and string table.
- Dependencies: Uses BFD for endian-safe decoding, section lookup, and section-content extraction; XCOFF-specific external layouts from `coff/rs6000.h`, `coff/xcoff.h`, and `libxcoff.h`. Also depends on `AIX_WEAK_SUPPORT` being forced on before headers.
- Integration role: `xcoff_dump()` dispatches by BFD format between object and core handling. `dump_xcoff32()` conditionally preloads sections/symbols depending on selected sub-options, then emits specialized views like `.loader`, `.except`, `.typchk`, traceback tag parsing from `.text`, and TOC symbol summaries.
- Risks: This code trusts many on-disk counts and offsets after basic I/O success; malformed loader/typecheck/traceback data could still stress consumers. Symbol iteration manually increments across aux entries and is easy to get wrong. Many paths are 32-bit-XCOFF-specific despite some 64-bit core support being conditionally printed under `BFD64`.
- Study notes: The best entry sequence is `xcoff_dump_obj()`/`xcoff_dump_core()` then `dump_xcoff32()`. For ABI-relevant behavior, inspect `dump_xcoff32_loader()`, `dump_xcoff32_traceback()`, and `dump_xcoff32_toc()`, since they decode loader records, traceback metadata, and TOC-related storage classes.
