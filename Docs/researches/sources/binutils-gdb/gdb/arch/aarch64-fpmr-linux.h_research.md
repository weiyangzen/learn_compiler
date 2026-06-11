# Research: sources/binutils-gdb/gdb/arch/aarch64-fpmr-linux.h

Source group: `group-000280-956bd340a992`
Grouped report: `Docs/researches/groups/group-000280-956bd340a992_research.md`

## `sources/binutils-gdb/gdb/arch/aarch64-fpmr-linux.h`
- Purpose: Linux-specific constant for AArch64 Floating Point Mode Register capability detection.
- Important symbols: `AARCH64_HWCAP2_FPMR`.
- Dependencies/integration: intended for auxv/HWCAP2 feature probing.
- Risks: hard-coded bit positions must stay aligned with kernel ABI.
- Study notes: tiny ABI shim header.
