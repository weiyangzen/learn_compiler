# Research: sources/binutils-gdb/ld/emulparams/elf32ppccommon.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/elf32ppccommon.sh`
Purpose: PLT-agnostic common PPC ELF settings shared by 32/64-bit and VxWorks variants. Key config: dynamic-undefined-weak support, shared/PIE, text/page sizes, stack symbols, small-data symbol behavior depending on shared mode, fixup/got1/got2 RELRO and reloc sections, native/libpath detection with endian-aware suffix selection. Dependencies/integration: foundational PPC emulation policy. Risks/study: libpath-suffix case logic is complex and important for multilib correctness.
