# Research: sources/bpf-next/arch/mips/include/asm/sgiarcs.h

Source group: `group-000782-28e18359cf15`
Grouped report: `Docs/researches/groups/group-000782-28e18359cf15_research.md`

## `sources/bpf-next/arch/mips/include/asm/sgiarcs.h`
- Purpose: full ARCS/ARC firmware ABI types, constants, ROM vector layout, boot block structures, and call wrappers for 32/64-bit kernel-to-firmware invocation.
- Key symbols: PROM error codes, device/component enums, `struct linux_romvec`, `SYSTEM_PARAMETER_BLOCK`, `PROMBLOCK`/`ROMVECTOR`, ARCS file/memory/time structs, and `ARC_CALL0..5` macros including `call_o32()` bridging.
- Dependencies/integration/risk: foundational for SGI firmware interaction and mixed-width calling. Main risk is ABI exactness: structure layout, integer widths, and the special 64-kernel-to-32-firmware call path must match firmware expectations exactly.
