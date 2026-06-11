# Research: sources/bpftrace/src/stdlib/include/asm/powerpc/types.h

Source group: `group-004695-09672524c311`
Grouped report: `Docs/researches/groups/group-004695-09672524c311_research.md`

## `sources/bpftrace/src/stdlib/include/asm/powerpc/types.h`
Purpose: powerpc type-selection header for UAPI integer model and vector ABI type. Important symbols: conditional include of `asm-generic/int-l64.h` vs `asm-generic/int-ll64.h` based on `__SANE_USERSPACE_TYPES__`, `__powerpc64__`, and `__KERNEL__`; declares `__vector128` as aligned 16-byte struct of four `__u32`. Integration role: preserves historical userspace type layout differences on 64-bit powerpc while exposing a vector-sized type likely needed by ABI-sensitive code. Risks/study notes: the `l64` vs `ll64` branch is ABI-relevant; consumers must understand that defining `__SANE_USERSPACE_TYPES__` changes exposed fundamental typedefs.
