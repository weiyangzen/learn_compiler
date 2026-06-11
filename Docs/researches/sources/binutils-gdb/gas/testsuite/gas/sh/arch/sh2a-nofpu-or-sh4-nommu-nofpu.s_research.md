# Research: sources/binutils-gdb/gas/testsuite/gas/sh/arch/sh2a-nofpu-or-sh4-nommu-nofpu.s

Source group: `group-000265-0464e8f3d6a5`
Grouped report: `Docs/researches/groups/group-000265-0464e8f3d6a5_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/sh/arch/sh2a-nofpu-or-sh4-nommu-nofpu.s`
- Purpose: generated whitelist for the `sh2a-nofpu-or-sh4-nommu-nofpu` combined profile.
- Important symbols/configuration: label `sh2a_nofpu_or_sh4_nommu_nofpu:`; there are no “introduced into” instructions in this file, so its meaning is entirely inherited-set composition from `sh`, `sh2`, and `sh2a-nofpu-or-sh3-nommu`.
- Dependencies/integration role: tests the architecture lattice in GAS, ensuring that a higher-level union profile resolves to the exact inherited instruction surface without adding extra opcodes.
- Risks/study notes: empty “introduced” section is meaningful and fragile; a future opcode-tag change could silently add or remove instructions here. This file is a good study point for understanding how SH architecture aliases are assembled from ancestor profiles.
