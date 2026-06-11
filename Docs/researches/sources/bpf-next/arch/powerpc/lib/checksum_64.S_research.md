# Research: sources/bpf-next/arch/powerpc/lib/checksum_64.S

Source group: `group-000833-3d6c4ed4d6a9`
Grouped report: `Docs/researches/groups/group-000833-3d6c4ed4d6a9_research.md`

## `sources/bpf-next/arch/powerpc/lib/checksum_64.S`
64-bit counterparts of the checksum and checksum-copy routines, with larger unrolled loops and explicit fold-down from 64-bit accumulation to 32/16-bit checksum results. Important symbols are the same three exports as the 32-bit file; the copy routine distinguishes source/destination exception points and unwinds saved registers on fault. Risks are the usual hand-scheduled assembly issues: alignment assumptions, XER carry dependence, and endian-specific treatment of trailing bytes / IPv6 pseudo-header layout.
