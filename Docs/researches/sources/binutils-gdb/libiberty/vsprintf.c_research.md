# Research: sources/binutils-gdb/libiberty/vsprintf.c

Source group: `group-000527-cc20a82f80a2`
Grouped report: `Docs/researches/groups/group-000527-cc20a82f80a2_research.md`

## `sources/binutils-gdb/libiberty/vsprintf.c`
- Purpose: old-style fallback `vsprintf` using `_doprnt` and a fake `FILE`.
- Important symbols/config: only compiled when `_IOSTRG` and `_IOWRT` are available; hardcodes internal `_cnt = 12000`.
- Dependencies/integration/risks/study notes: deeply libc-implementation-specific compatibility code. The fixed internal count and lack of caller-buffer sizing make this the riskiest formatting shim in the subset.
