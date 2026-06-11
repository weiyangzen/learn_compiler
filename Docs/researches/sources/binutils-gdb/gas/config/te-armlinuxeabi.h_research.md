# Research: sources/binutils-gdb/gas/config/te-armlinuxeabi.h

Source group: `group-000206-b8428cad499d`
Grouped report: `Docs/researches/groups/group-000206-b8428cad499d_research.md`

## `sources/binutils-gdb/gas/config/te-armlinuxeabi.h`
Linux ARM EABI environment: it includes `te-linux.h`, then sets `FPU_DEFAULT FPU_ARCH_SOFTVFP` and `EABI_DEFAULT EF_ARM_EABI_VER5`. Its role is the Linux analogue of `te-armeabi.h`. Main study point is how environment headers compose Linux lexical defaults with ARM ABI defaults.
