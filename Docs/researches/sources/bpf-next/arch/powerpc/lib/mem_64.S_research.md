# Research: sources/bpf-next/arch/powerpc/lib/mem_64.S

Source group: `group-000833-3d6c4ed4d6a9`
Grouped report: `Docs/researches/groups/group-000833-3d6c4ed4d6a9_research.md`

## `sources/bpf-next/arch/powerpc/lib/mem_64.S`
64-bit memset family plus backward-copy memmove support. It exports non-KASAN helpers `__memset16/__memset32/__memset64`, the public `memset`, and `memmove`; `memset` aligns to 8 bytes and then uses 64-byte unrolled stores. Integration is with KASAN wrappers and the broader memcpy implementation elsewhere; the visible risk is mostly alignment/tail logic in hot assembly.
