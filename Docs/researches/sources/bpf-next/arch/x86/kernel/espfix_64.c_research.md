# Research: sources/bpf-next/arch/x86/kernel/espfix_64.c

Source group: `group-000928-e4c6973b5936`
Grouped report: `Docs/researches/groups/group-000928-e4c6973b5936_research.md`

## `sources/bpf-next/arch/x86/kernel/espfix_64.c`
Sets up the 64-bit ESPFIX mechanism that works around 16-bit `IRET` truncating `%rsp` and leaking kernel state. Important pieces are per-CPU `espfix_stack`/`espfix_waddr`, alias-address computation in `espfix_base_addr()`, randomized page/slot placement, and page-table setup in `init_espfix_bsp()`/`init_espfix_ap()`. Dependencies include page-table allocation primitives, per-CPU data, randomization, paravirt page-table hooks, and the `X86_FEATURE_FRED` fast-exit case. Integration role is security and correctness for returns to 16-bit segments; risks are page-table alias complexity, CPU-hotplug-time lazy setup races, and special mapping attributes (read-only, global, encrypted) that must be consistent. Study note: the trick depends on mapping each ministack many times 64K apart so the low 16 bits match any required return alias.
