# Research: sources/bpf-next/arch/powerpc/lib/copy_32.S

Source group: `group-000833-3d6c4ed4d6a9`
Grouped report: `Docs/researches/groups/group-000833-3d6c4ed4d6a9_research.md`

## `sources/bpf-next/arch/powerpc/lib/copy_32.S`
32-bit implementations of `memset`, `memcpy`, `memmove`, and `__copy_tofrom_user`, with dcbz-accelerated cacheline paths and exception-aware usercopy. `patch_site` hooks let early boot replace the “no-cache” jumps once caches are live, and KASAN exports wrap the same entry points. The biggest study area is `__copy_tofrom_user`: it has multi-stage fault recovery logic that computes uncopied bytes and can retry byte-at-a-time after read faults.
