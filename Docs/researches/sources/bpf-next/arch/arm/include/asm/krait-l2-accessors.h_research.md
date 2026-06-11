# Research: sources/bpf-next/arch/arm/include/asm/krait-l2-accessors.h

Source group: `group-000692-6d084011f515`
Grouped report: `Docs/researches/groups/group-000692-6d084011f515_research.md`

## `sources/bpf-next/arch/arm/include/asm/krait-l2-accessors.h`
Purpose: declarations for Krait L2 indirect register access. It exposes `krait_set_l2_indirect_reg()` and `krait_get_l2_indirect_reg()`. Integration role is SoC-specific cache controller tuning/maintenance. Risk/study: no locking or register ABI details are visible here.
