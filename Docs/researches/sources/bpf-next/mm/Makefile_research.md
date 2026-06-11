# Research: sources/bpf-next/mm/Makefile

Source group: `group-003994-ec6b14c4742b`
Grouped report: `Docs/researches/groups/group-003994-ec6b14c4742b_research.md`

## `sources/bpf-next/mm/Makefile`
- Purpose: build orchestration for the Linux memory manager subtree.
- Important symbols/configuration: disables KASAN/KCSAN/KCOV on selected hot or noisy objects; sets `KCSAN_INSTRUMENT_BARRIERS := y`; composes `mmu-y` conditionally on `CONFIG_MMU`, `CONFIG_CROSS_MEMORY_ATTACH`, and `CONFIG_64BIT`; maps many `CONFIG_*` symbols to object inclusion.
- Integration role: directly determines whether this subset’s implementation files are built: `zswap.o` under `CONFIG_ZSWAP`, `zsmalloc.o` under `CONFIG_ZSMALLOC`, `balloon.o` under `CONFIG_BALLOON`, `bootmem_info.o` under `CONFIG_HAVE_BOOTMEM_INFO_NODE`, `bpf_memcontrol.o` under `CONFIG_BPF_SYSCALL && CONFIG_MEMCG`, `backing-dev.o` unconditionally.
- Risks: sanitizer/coverage exclusions mean bugs in these files may be less visible to tooling; object inclusion often depends on multiple config gates, so source presence does not imply runtime availability.
- Study notes: use this file as the ground truth for which Kconfig symbols matter for each MM source file and for why some subsystems are always present versus optional.
