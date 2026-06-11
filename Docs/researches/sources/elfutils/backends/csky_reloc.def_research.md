# Research: sources/elfutils/backends/csky_reloc.def

Source group: `group-004703-6a4cfd518993`
Grouped report: `Docs/researches/groups/group-004703-6a4cfd518993_research.md`

## `sources/elfutils/backends/csky_reloc.def`
Purpose: relocation inventory for C-SKY/CKCORE, including classic, GOT/PLT, HI/LO split, PC-relative, and TLS relocations. Consumed by `common-reloc.c`.

Dependencies: relocation macro expansion. Integration role: source of relocation naming/validation policy for the C-SKY backend.

Risks/study notes: usage masks vary between `REL`, `DYN`, and `EXEC|DYN`; they are policy-bearing, not just descriptive. The naming mix (`ADDR32`, `PCRELIMM8BY4`, `TLS_*`) mirrors toolchain ABI names closely.
