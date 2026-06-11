# Research: sources/elfutils/backends/alpha_reloc.def

Source group: `group-004703-6a4cfd518993`
Grouped report: `Docs/researches/groups/group-004703-6a4cfd518993_research.md`

## `sources/elfutils/backends/alpha_reloc.def`
Purpose: declarative Alpha relocation inventory and valid ELF object uses. It is consumed by `common-reloc.c`.

Dependencies: relocation macro expansion. Integration role: shared source for relocation naming/validation across the Alpha backend.

Risks/study notes: `COPY` is marked `0` rather than `EXEC|DYN`, unlike many backends, so consumers rely on this file for policy, not just naming.
