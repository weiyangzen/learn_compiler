# Research: sources/bpf-next/arch/powerpc/mm/book3s32/kuap.c

Source group: `group-000835-bf73ab2f7aa5`
Grouped report: `Docs/researches/groups/group-000835-bf73ab2f7aa5_research.md`

## `sources/bpf-next/arch/powerpc/mm/book3s32/kuap.c`
Provides 32-bit KUAP setup via `setup_kuap(bool disabled)`. When enabled it sets `SR_KS` in current and init segment state using `update_user_segments()`, then only the boot CPU mutates `cur_cpu_spec->mmu_features` or emits the activation log. Integration is with per-task `thread.sr0`, `init_mm.context.sr0`, and SMP boot sequencing; study note: feature toggling is intentionally boot-CPU-only, so secondary CPUs consume already-decided policy rather than re-deciding it.
