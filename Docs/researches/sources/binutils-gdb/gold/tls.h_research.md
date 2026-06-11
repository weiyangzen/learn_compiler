# Research: sources/binutils-gdb/gold/tls.h

Source group: `group-000450-309a7da3b4a1`
Grouped report: `Docs/researches/groups/group-000450-309a7da3b4a1_research.md`

## `sources/binutils-gdb/gold/tls.h`
- Purpose: shared TLS relocation utilities used by target backends.
- Important symbols/configuration: `tls::Tls_optimization` enum (`NONE`, `TO_LD`, `TO_LE`, `TO_IE`); inline helpers `check_range` and `check_tls`.
- Dependencies: `elfcpp.h` and `reloc.h` for ELF types and relocation context.
- Integration role: provides common vocabulary and validation hooks for per-target TLS relaxation/relocation code; `tilegx.cc` uses the enum heavily.
- Risks: `check_range` uses `offset > view_size`, so callers must understand whether equality is valid for their relocation width; helpers report errors rather than aborting.
- Study notes: this header is policy-light; targets still decide which optimizations are legal.
