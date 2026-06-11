# Research: sources/bpf-next/arch/powerpc/lib/memcpy_64.S

Source group: `group-000833-3d6c4ed4d6a9`
Grouped report: `Docs/researches/groups/group-000833-3d6c4ed4d6a9_research.md`

## `sources/bpf-next/arch/powerpc/lib/memcpy_64.S`
Generic 64-bit memcpy with runtime feature fixups selecting either a POWER7 implementation or scalar in-file logic, plus a simple little-endian bootstrap fallback. The big-endian scalar path handles aligned, source-unaligned, and destination-unaligned cases using 8-byte loads/stores and bit shifts to rebuild data words. Integration is with KASAN exports and feature-fixup infrastructure; semantic note: overlap is not handled here, `memmove` is separate.
