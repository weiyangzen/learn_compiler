# Research: sources/bpf-next/scripts/recordmcount.c

Source group: `group-004190-4a5c1eb63455`
Grouped report: `Docs/researches/groups/group-004190-4a5c1eb63455_research.md`

## `sources/bpf-next/scripts/recordmcount.c`
In-place ELF rewriter for dynamic ftrace: scans relocations to `mcount`/`__fentry__`, builds `__mcount_loc` plus companion relocation sections, and optionally patches ignored call sites to architecture-specific NOPs. Important elements are the file-mapping/write helpers, architecture-specific `make_nop_*` logic, `do_file()`, and the macro-generated 32/64-bit workers from `recordmcount.h`; it depends heavily on ELF relocation semantics per architecture, so the main risks are incomplete arch coverage, relocation-format edge cases, and binary corruption if append/rewrite assumptions break.
