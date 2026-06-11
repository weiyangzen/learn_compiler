# Research: sources/bpf-next/include/linux/perf_regs.h

Source group: `group-003797-5b43a7935ae7`
Grouped report: `Docs/researches/groups/group-003797-5b43a7935ae7_research.md`

## `sources/bpf-next/include/linux/perf_regs.h`
- Small abstraction layer for perf register capture and validation.
- Important symbols are `struct perf_regs`, `PERF_REG_EXTENDED_MASK`, and the APIs `perf_reg_value()`, `perf_reg_validate()`, `perf_reg_abi()`, and `perf_get_regs_user()`, with fallback stubs when `CONFIG_HAVE_PERF_REGS` is disabled.
- Dependencies include task-stack helpers and architecture-specific `<asm/perf_regs.h>` when available.
- Integration role: perf sampling code uses this to carry arch-neutral register snapshots for user or interrupt contexts.
- Risks and study notes: when arch support is absent, the helpers quietly degrade to zeros or `PERF_SAMPLE_REGS_ABI_NONE`; callers must validate masks and not assume register sampling exists.
