# Research: sources/bpf-next/arch/openrisc/kernel/patching.c

Source group: `group-000800-815a9778de89`
Grouped report: `Docs/researches/groups/group-000800-815a9778de89_research.md`

## `sources/bpf-next/arch/openrisc/kernel/patching.c`
- Purpose: low-level runtime text poking via temporary fixmap mapping.
- Important symbols: `patch_map`, `__patch_insn_write`, `patch_insn_write`, `patch_lock`.
- Dependencies/integration: depends on fixmap support, `core_kernel_text()`, `vmalloc_to_page()`, icache invalidation.
- Risks/study notes: only patches 4-byte aligned single instructions; maps text writable through fixmap and invalidates icache on mapped alias, so correctness depends on coherent physical targeting and sufficient synchronization.
