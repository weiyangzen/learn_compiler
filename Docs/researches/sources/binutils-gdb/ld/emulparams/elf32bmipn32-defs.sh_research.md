# Research: sources/binutils-gdb/ld/emulparams/elf32bmipn32-defs.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/elf32bmipn32-defs.sh`
Purpose: Shared definitions for MIPS N32 and related 64-bit emulations. Key config: chooses `ELFSIZE` from `EMULATION_NAME`, native/libpath detection, `LIBPATH_SUFFIX=$ELFSIZE`, shared/PIE generation, MIPS GOT/GP/dynreloc handling, small-data sections, magic symbols, `.interp`/`.MIPS.abiflags`/`.MIPS.xhash`/`.reginfo`, and discard of unsupported `.MIPS.content*`/`.MIPS.events*`. Dependencies/integration: sourced by multiple n32/64/traditional MIPS variants. Risks/study: shell-case logic on `EMULATION_NAME` is a control point and can hard-fail for unhandled names.
