# Research: sources/binutils-gdb/gdb/arch/aarch64-pauth-linux.h

Source group: `group-000280-956bd340a992`
Grouped report: `Docs/researches/groups/group-000280-956bd340a992_research.md`

## `sources/binutils-gdb/gdb/arch/aarch64-pauth-linux.h`
- Purpose: Linux-specific capability/regset constants for AArch64 pointer authentication.
- Important symbols: `AARCH64_HWCAP_PACA`, `AARCH64_LINUX_SIZEOF_PAUTH`.
- Dependencies/integration: likely used by Linux AArch64 target code when deciding whether to expose PAC masks/registers.
- Risks: again ABI bit positions and sizes are critical.
- Study notes: pairs conceptually with PAC mask handling in generic `aarch64.c`.
