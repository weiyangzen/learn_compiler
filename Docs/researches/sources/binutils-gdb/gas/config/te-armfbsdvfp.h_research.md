# Research: sources/binutils-gdb/gas/config/te-armfbsdvfp.h

Source group: `group-000206-b8428cad499d`
Grouped report: `Docs/researches/groups/group-000206-b8428cad499d_research.md`

## `sources/binutils-gdb/gas/config/te-armfbsdvfp.h`
FreeBSD ARM soft-VFP environment: it includes `te-armfbsdeabi.h` and sets `FPU_DEFAULT FPU_ARCH_SOFTVFP`. Purpose is to refine ARM/FreeBSD defaults without new logic. Important dependency is the include chain; study it as a composed config layer.
