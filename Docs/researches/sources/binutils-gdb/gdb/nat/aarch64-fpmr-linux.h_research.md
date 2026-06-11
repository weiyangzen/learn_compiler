# Research: sources/binutils-gdb/gdb/nat/aarch64-fpmr-linux.h

Source group: `group-000332-760403e3e742`
Grouped report: `Docs/researches/groups/group-000332-760403e3e742_research.md`

## `sources/binutils-gdb/gdb/nat/aarch64-fpmr-linux.h`
- Purpose: Linux-native compatibility header for AArch64 Floating Point Mode Register feature detection.
- Important symbols/config: `HWCAP2_FPMR` fallback definition.
- Dependencies/integration: depends on `<asm/hwcap.h>` and exists so native code can compile against older kernel headers that lack the bit definition.
- Risks/study notes: purely a compatibility shim; runtime code must still verify actual kernel/userspace support separately.
