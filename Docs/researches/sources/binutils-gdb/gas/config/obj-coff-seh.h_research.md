# Research: sources/binutils-gdb/gas/config/obj-coff-seh.h

Source group: `group-000173-8cda1cea4886`
Grouped report: `Docs/researches/groups/group-000173-8cda1cea4886_research.md`

## `sources/binutils-gdb/gas/config/obj-coff-seh.h`
- Purpose: shared declarations/macros for COFF SEH pseudo-op support and in-memory unwind context structures.
- Important symbols/configuration: `SEH_CMDS` macro injects pseudo-op table entries; `seh_prologue_element`, `seh_context`, `seh_kind`; copied PE unwind constants like `UNW_FLAG_*`, `UWOP_*`, `PEX64_*`.
- Dependencies: assumes GAS core types `segT`, `symbolS`, `expressionS`, `offsetT`; conditionally avoids including `coff/pe.h` by re-declaring needed constants.
- Integration role: forms the contract between the shared helper source, parser/emitter source, and `obj-coff.c` inclusion site.
- Risks/study notes: it intentionally duplicates ABI constants from PE headers; divergence from `coff/pe.h` would be dangerous. The many `static` forward declarations are tailored to `.c` inclusion inside `obj-coff.c`, not normal separate compilation.
