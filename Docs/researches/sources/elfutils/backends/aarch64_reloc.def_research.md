# Research: sources/elfutils/backends/aarch64_reloc.def

Source group: `group-004703-6a4cfd518993`
Grouped report: `Docs/researches/groups/group-004703-6a4cfd518993_research.md`

## `sources/elfutils/backends/aarch64_reloc.def`
Purpose: declarative list of AArch64 relocation types and which ELF file classes may legally use them (`REL`, `EXEC`, `DYN`). It feeds `common-reloc.c` via macro expansion.

Dependencies: `RELOC_TYPE` consumer macros from `common-reloc.c`. Integration role: source of truth for relocation-name lookup, validation, and special predicates (`NONE`, `RELATIVE`, `COPY`).

Risks/study notes: this file is pure data, but omissions or wrong usage masks change loader/checker behavior globally. It includes TLS and TLSDESC families, so ABI coverage is broad.
