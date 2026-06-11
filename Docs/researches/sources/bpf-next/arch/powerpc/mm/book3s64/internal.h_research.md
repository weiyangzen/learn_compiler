# Research: sources/bpf-next/arch/powerpc/mm/book3s64/internal.h

Source group: `group-000835-bf73ab2f7aa5`
Grouped report: `Docs/researches/groups/group-000835-bf73ab2f7aa5_research.md`

## `sources/bpf-next/arch/powerpc/mm/book3s64/internal.h`
Small internal header exposing static keys and stress toggles used across Book3S64 hash code. It declares `stress_slb_enabled`, `stress_hpt_enabled`, `no_slb_preload`, corresponding jump labels, inline query helpers, and `hpt_do_stress()`. Integration role is coordination: performance/debug behaviors are compiled in once and toggled cheaply at runtime.
