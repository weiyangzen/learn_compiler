# Research: sources/bpf-next/arch/sh/lib/copy_page.S

Source group: `group-000883-6d54a3331d84`
Grouped report: `Docs/researches/groups/group-000883-6d54a3331d84_research.md`

## `sources/bpf-next/arch/sh/lib/copy_page.S`
- Purpose: optimized page copy and fault-tolerant `__copy_user` implementation.
- Important symbols: `copy_page` copies `PAGE_SIZE` in 32-byte bursts; `__copy_user` has alignment-specialized paths (`.L_dest00`, `.L_dest10`, `.L_dest01/.L_dest11`) plus exception-table based remaining-byte returns.
- Dependencies/integration: core page copy/uaccess hot paths; SH4 uses `movca.l` for cache-friendly stores.
- Risks/study notes: alignment-specialized code is intricate and endian-dependent; exception unwinding restores saved registers and returns “bytes not copied”.
