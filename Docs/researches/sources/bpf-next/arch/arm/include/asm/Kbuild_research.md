# Research: sources/bpf-next/arch/arm/include/asm/Kbuild

Source group: `group-000691-17593253fe06`
Grouped report: `Docs/researches/groups/group-000691-17593253fe06_research.md`

## `sources/bpf-next/arch/arm/include/asm/Kbuild`
Purpose: Declares generic and generated ARM asm headers for Kbuild header export/install.

Important symbols/configuration: `generic-y += early_ioremap.h extable.h flat.h parport.h`; `generated-y += mach-types.h unistd-nr.h`.

Dependencies/integration: Used during header generation/export.

Risks/study notes: Small build-plumbing file; mistakes here affect exported header sets.
