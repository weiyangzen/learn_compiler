# Research: sources/bpf-next/arch/powerpc/include/uapi/asm/types.h

Source group: `group-000817-97be437de666`
Grouped report: `Docs/researches/groups/group-000817-97be437de666_research.md`

## `sources/bpf-next/arch/powerpc/include/uapi/asm/types.h`
Purpose: defines PowerPC userspace integer model selection (`int-l64` vs `int-ll64`) and the 16-byte-aligned `__vector128` type. Dependencies/integration: foundational ABI typing, especially for PPC64 legacy user expectations; risk/study note: the conditional `__SANE_USERSPACE_TYPES__` escape hatch preserves historical l64 userspace ABI.
