# Research: sources/bpf-next/arch/arm64/kvm/hyp/nvhe/list_debug.c

Source group: `group-000737-4c5140e6d8a0`
Grouped report: `Docs/researches/groups/group-000737-4c5140e6d8a0_research.md`

## `sources/bpf-next/arch/arm64/kvm/hyp/nvhe/list_debug.c`
- Purpose: nVHE-local list corruption checks mirroring `lib/list_debug.c` without pulling in the full kernel implementation.
- Important symbols/config: `NVHE_CHECK_DATA_CORRUPTION()` wraps `BUG()` or `WARN_ON(1)` depending on `CONFIG_BUG_ON_DATA_CORRUPTION`; exported slowpaths are `__list_add_valid_or_report()` and `__list_del_entry_valid_or_report()`.
- Dependencies/integration: depends on `struct list_head`, poison values, and is used implicitly by list debug instrumentation in hyp code paths.
- Risks/study notes: this is purely diagnostic and intentionally simple; a corruption hit in hyp is severe because it may crash EL2.
