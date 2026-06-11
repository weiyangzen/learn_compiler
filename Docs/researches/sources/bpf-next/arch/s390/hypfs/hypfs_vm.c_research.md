# Research: sources/bpf-next/arch/s390/hypfs/hypfs_vm.c

Source group: `group-000863-f43c2e81d8e3`
Grouped report: `Docs/researches/groups/group-000863-f43c2e81d8e3_research.md`

## `sources/bpf-next/arch/s390/hypfs/hypfs_vm.c`
- Purpose: z/VM debugfs backend using DIAG 2FC to snapshot guest accounting records.
- Important symbols: query selectors `local_guest`, `all_guests`, `diag2fc_guest_query`; `diag2fc()` issues diagnose with EBCDIC-converted userid/group and returns negative residual; `diag2fc_store()` sizes then vmallocs/retries until capture succeeds; `dbfs_diag2fc_create()` adds TOD/count header.
- Dependencies/integration: only active on `machine_is_vm()`, chooses between all-guests or local-guest query based on what the hypervisor allows, and exports through debugfs file `diag_2fc`.
- Risks/study notes: DIAG 2FC size/read loop is optimistic and retries on buffer-too-small behavior by reallocating; residual-count API is slightly unusual and worth checking against asm diag spec.
