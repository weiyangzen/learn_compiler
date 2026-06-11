# Research: sources/bpf-next/drivers/crypto/allwinner/sun8i-ss/sun8i-ss-core.c

Source group: `group-001221-eb236b6163f5`
Grouped report: `Docs/researches/groups/group-001221-eb236b6163f5_research.md`

## `sources/bpf-next/drivers/crypto/allwinner/sun8i-ss/sun8i-ss-core.c`
Purpose: core platform driver for the older Security System block, defining SoC variants (`ss_a80_variant`, `ss_a83t_variant`), algorithm template registration, flow allocation, IRQ completion, clock/reset/runtime-PM management, and debugfs stats. Important symbols: `sun8i_ss_run_task()` iterates per-SG chunk, reprogramming IV and source/destination registers for each fragment; `allocate_flows()` creates per-flow crypto engines and scratch buffers; `sun8i_ss_register_algs()` filters algorithms by variant capability before registration. Dependencies/integration: ties together cipher/hash/prng subdrivers through `ss_algs`, `sun8i-ss.h`, DT match data, and runtime PM; hash and PRNG support are Kconfig-gated in the static template table. Risks/study notes: `ss_algs` is global mutable state shared across devices; capability tables again use `char` arrays with `SS_ID_NOTSUPP == 0xFF`; per-SG register reprogramming implies more interrupt/completion churn than CE’s descriptor-ring style.
