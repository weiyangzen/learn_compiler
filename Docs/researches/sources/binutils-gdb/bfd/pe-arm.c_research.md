# Research: sources/binutils-gdb/bfd/pe-arm.c

Source group: `group-000144-5f1c5d9f206f`
Grouped report: `Docs/researches/groups/group-000144-5f1c5d9f206f_research.md`

## `sources/binutils-gdb/bfd/pe-arm.c`
Purpose: generic ARM PECOFF backend wrapper used to instantiate normal ARM PE targets, or to serve as a base for variants like WinCE.

Important symbols/configuration: default targets (`arm_pe_le_vec`, `arm_pe_be_vec`), `COFF_WITH_PE`, `PCRELOFFSET true`, `COFF_LONG_SECTION_NAMES`, section-alignment table for standard PE sections plus `.zdebug`, and default ARM interworking hook aliases (`bfd_armpe_*`) unless overridden by a wrapper.

Dependencies: includes `coff-arm.c`, so most real logic lives there. Depends on shared PE/COFF macro contracts expected by the generic ARM COFF source.

Integration role: macro-driven target instantiation. It sets PE/ARM policy knobs and then reuses the shared ARM COFF implementation.

Risks: the alignment table is part of output ABI/layout policy; wrong values affect section alignment in produced files. Interworking hook selection is compile-time, so variant wrappers must override before inclusion or they silently inherit defaults.

Study notes: treat this as the configuration layer for `coff-arm.c`. The most useful comparison is with `pe-arm-wince.c`, which shows which knobs are expected to vary per ARM PE subtarget.
