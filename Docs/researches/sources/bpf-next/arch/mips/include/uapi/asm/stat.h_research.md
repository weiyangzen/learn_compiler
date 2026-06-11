# Research: sources/bpf-next/arch/mips/include/uapi/asm/stat.h

Source group: `group-000786-6ece70396f32`
Grouped report: `Docs/researches/groups/group-000786-6ece70396f32_research.md`

## `sources/bpf-next/arch/mips/include/uapi/asm/stat.h`
- Purpose: MIPS `stat`/`stat64` UAPI structure definitions, split by `_MIPS_SIM` ABI mode.
- Important symbols: ABI32/NABI32 `struct stat` and `struct stat64`, ABI64 `struct stat`, `STAT_HAVE_NSEC`.
- Dependencies/integration: keyed by `asm/sgidefs.h` ABI selection macros and kernel scalar typedefs from `linux/types.h`.
- Risks/study notes: layout is heavily padded for glibc/kernel compatibility; comments explicitly call out matching old glibc and 64-bit kernel layouts, so field order/padding is critical.
