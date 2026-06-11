# Research: sources/bpf-next/arch/sparc/lib/M7copy_to_user.S

Source group: `group-000894-3a127dde5018`
Grouped report: `Docs/researches/groups/group-000894-3a127dde5018_research.md`

## `sources/bpf-next/arch/sparc/lib/M7copy_to_user.S`
This is the M7 store-side wrapper over `M7memcpy.S`, defining `STORE(... %asi)`, `STORE_ASI`, `STORE_MRU_ASI`, `EX_ST`, `EX_ST_FP`, and `EX_RETVAL(0)`. The visible configuration shows that M7 user copies can use block-init stores with distinct MRU/LRU ASIs while still checking `%asi` in `PREAMBLE` before falling back to `raw_copy_in_user`. Main study note: this file is mostly policy; the real behavior lives in `M7memcpy.S` plus Memcpy-utils fixup helpers.
