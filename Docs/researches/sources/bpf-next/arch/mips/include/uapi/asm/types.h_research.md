# Research: sources/bpf-next/arch/mips/include/uapi/asm/types.h

Source group: `group-000786-6ece70396f32`
Grouped report: `Docs/researches/groups/group-000786-6ece70396f32_research.md`

## `sources/bpf-next/arch/mips/include/uapi/asm/types.h`
- Purpose: selects the userspace integer model for MIPS UAPI.
- Important symbols: conditional inclusion of `asm-generic/int-l64.h` versus `int-ll64.h`, controlled by `_MIPS_SZLONG` and `__SANE_USERSPACE_TYPES__`.
- Dependencies/integration: affects userspace-visible scalar type widths for non-kernel builds only.
- Risks/study notes: this header exists to preserve historical userspace expectations; tooling like `perf` can opt into saner types via `__SANE_USERSPACE_TYPES__`.
