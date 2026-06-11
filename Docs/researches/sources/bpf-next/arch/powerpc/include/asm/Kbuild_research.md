# Research: sources/bpf-next/arch/powerpc/include/asm/Kbuild

Source group: `group-000810-e75e84fb258d`
Grouped report: `Docs/researches/groups/group-000810-e75e84fb258d_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/Kbuild`
Purpose: Kbuild metadata for generated and generic-exported PowerPC asm headers.

Important symbols/configuration: `generated-y += syscall_table_32.h`, `syscall_table_64.h`, `syscall_table_spu.h`; `generic-y += agp.h`, `mcs_spinlock.h`, `qrwlock.h`, `early_ioremap.h`.

Dependencies: Linux Kbuild include generation pipeline.

Integration role: Declares which headers are synthesized during build and which asm headers alias generic implementations.

Risks: Misdeclared generated headers break install/export phases rather than compilation units directly.

Study notes: Small but build-critical; affects header staging.
