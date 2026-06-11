# Research: sources/elfutils/backends/arm_reloc.def

Source group: `group-004703-6a4cfd518993`
Grouped report: `Docs/researches/groups/group-004703-6a4cfd518993_research.md`

## `sources/elfutils/backends/arm_reloc.def`
Purpose: ARM relocation inventory with valid object-class masks. It covers classic, THUMB, TLS, GOT/PLT, and GNU extension relocations.

Dependencies: `common-reloc.c` macro consumer. Integration role: relocation naming and policy source for the ARM backend.

Risks/study notes: the file is very broad and includes oddities like `NONE` being valid in `ET_REL` “really is used in ET_REL on ARM.” Such comments encode compatibility assumptions worth preserving.
