# Research: sources/bpf-next/arch/mips/include/uapi/asm/statfs.h

Source group: `group-000786-6ece70396f32`
Grouped report: `Docs/researches/groups/group-000786-6ece70396f32_research.md`

## `sources/bpf-next/arch/mips/include/uapi/asm/statfs.h`
- Purpose: MIPS filesystem stats UAPI, including 32/64-bit variants.
- Important symbols: `fsid_t`, `struct statfs`, ABI-specific `struct statfs64`, and ABI64 `compat_statfs64`.
- Dependencies/integration: depends on `_MIPS_SIM` selection and kernel integer types; used by `statfs` syscalls and compat layers.
- Risks/study notes: ABI32 and ABI64 use different 64-bit forms; comments indicate LFAPI cleanup versus legacy ABI baggage.
