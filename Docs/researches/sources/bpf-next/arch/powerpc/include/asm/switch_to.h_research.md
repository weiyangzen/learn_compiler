# Research: sources/bpf-next/arch/powerpc/include/asm/switch_to.h

Source group: `group-000816-01d56537312d`
Grouped report: `Docs/researches/groups/group-000816-01d56537312d_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/switch_to.h`
- Context-switch and per-thread execution-state management declarations.
- It defines `switch_to()` via `__switch_to()`, exposes helpers for BookE debug-register switching, math/Altivec/VSX/SPE/TM restore and giveup paths, `clear_task_ebb()`, KVM save hooks, and thread-ID register setup.
- Dependencies include `linux/sched.h`, `reg.h`, task/thread structures, and many config options (`CONFIG_PPC_FPU`, `ALTIVEC`, `VSX`, `SPE`, `PPC_BOOK3S_64`).
- Risks/study notes: disabling kernel use of FP/Altivec/VSX/SPE is implemented by clearing MSR bits through `msr_check_and_clear()`, so ordering with lazy-save logic matters; lots of stubs compile out when features are disabled, which affects call-path expectations.
