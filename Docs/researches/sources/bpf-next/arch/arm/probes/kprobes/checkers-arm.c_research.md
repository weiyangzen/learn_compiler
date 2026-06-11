# Research: sources/bpf-next/arch/arm/probes/kprobes/checkers-arm.c

Source group: `group-000718-380f1359265a`
Grouped report: `Docs/researches/groups/group-000718-380f1359265a_research.md`

## `sources/bpf-next/arch/arm/probes/kprobes/checkers-arm.c`
- Purpose: ARM-specific checker callbacks that annotate decoded instructions with stack-usage and register-usage metadata.
- Important symbols: `arm_check_stack()`, `arm_stack_checker[]`, `arm_check_regs_nouse()`, `arm_check_regs_normal()`, `arm_check_regs_ldmstm()`, `arm_check_regs_mov_ip_sp()`, `arm_check_regs_ldrdstrd()`, `arm_regs_checker[]`.
- Dependencies: reuses `probes_decode_insn()` with a small checker-only decode table, plus `stack_check_actions[]` from `checkers-common.c`.
- Integration role: checker arrays are attached to the ARM action table; `probes_decode_insn()` runs them before final decode action so `arch_prepare_kprobe()` and optprobes can reason about stack cost and PC use.
- Risks: stack classification is intentionally conservative; unsupported addressing shapes become `STACK_USE_UNKNOWN` or rejection. Register-usage inference depends on decode-table `type_regs`, so table drift would invalidate optimization decisions.
- Study notes: `arm_check_stack()` is itself a mini decoder layered on top of the main decoder framework, which is a useful pattern reused elsewhere.
