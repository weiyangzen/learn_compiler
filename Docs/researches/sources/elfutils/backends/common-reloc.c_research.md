# Research: sources/elfutils/backends/common-reloc.c

Source group: `group-004703-6a4cfd518993`
Grouped report: `Docs/researches/groups/group-004703-6a4cfd518993_research.md`

## `sources/elfutils/backends/common-reloc.c`
Purpose: shared code generator for backend relocation support. Using `BACKEND`, `RELOC_PREFIX`, and the included `*.def` file, it builds PIC-friendly relocation-name tables, validity masks, per-ELF-type use checks, and optional predicates for `NONE`, `COPY`, and `RELATIVE`.

Dependencies: heavy macro metaprogramming with backend-provided defines and `libebl_CPU.h`; runtime dependence on `gelf_getehdr()`. Integration role: central abstraction that prevents each backend from reimplementing reloc-name/validation boilerplate.

Risks/study notes: this file is extremely sensitive to macro context and included order. `EBLHOOK(reloc_valid_use)` indexes `reloc_valid[reloc]` after optional `RELOC_TYPE_ID` rewriting without an explicit bounds check, so correctness assumes callers already provide a valid reloc number.
