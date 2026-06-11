# Research: sources/bpftrace/src/stdlib/include/asm/mips/fcntl.h

Source group: `group-004694-e4f87e418ee7`
Grouped report: `Docs/researches/groups/group-004694-e4f87e418ee7_research.md`

## `sources/bpftrace/src/stdlib/include/asm/mips/fcntl.h`
Purpose: MIPS-specific `fcntl` constants and layout hooks layered on the generic header. Important symbols/configuration: MIPS `O_*` values, `_MIPS_SIM`/`_MIPS_SIM_ABI64` handling, `__ARCH_FLOCK_EXTRA_SYSID`, and `__ARCH_FLOCK_PAD`. Dependencies: `asm/sgidefs.h`, `asm-generic/fcntl.h`, and `__BITS_PER_LONG`. Integration: preserves MIPS ABI differences while reusing generic structure definitions where possible. Risks/study notes: the flock padding/sysid hooks make this layout-sensitive, not just constant-sensitive.
