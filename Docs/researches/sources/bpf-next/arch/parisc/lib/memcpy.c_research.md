# Research: sources/bpf-next/arch/parisc/lib/memcpy.c

Source group: `group-000806-f1c836cc48e1`
Grouped report: `Docs/researches/groups/group-000806-f1c836cc48e1_research.md`

## `sources/bpf-next/arch/parisc/lib/memcpy.c`
- Purpose: wraps `pa_memcpy` into Linux copy primitives: `raw_copy_to_user`, `raw_copy_from_user`, `memcpy`, and a small nofault policy helper.
- Important symbols/deps: `mtsp(get_kernel_space(), SR_TEMP1/SR_TEMP2)`, `get_user_space()`, `prober_user`, `PAGE_ALIGN_DOWN`, `pa_memcpy`, and exported `raw_copy_to_user`, `raw_copy_from_user`, `memcpy`. Risk/study notes: `raw_copy_from_user` pre-probes each page before copying, so behavior depends on `prober_user`; `copy_from_kernel_nofault_allowed` is intentionally minimal and only rejects near-null addresses.
