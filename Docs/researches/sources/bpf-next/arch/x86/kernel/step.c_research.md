# Research: sources/bpf-next/arch/x86/kernel/step.c

Source group: `group-000932-e2e6afcdab61`
Grouped report: `Docs/researches/groups/group-000932-e2e6afcdab61_research.md`

## `sources/bpf-next/arch/x86/kernel/step.c`
- Purpose: ptrace/debugger single-step and block-step control, including TF/BTF bookkeeping and instruction inspection for `popf`/`iret`-style TF changes.
- Important symbols/config: `convert_ip_to_linear()`, `is_setting_trap_flag()`, `enable_single_step()`, `set_task_blockstep()`, `user_enable_single_step()`, `user_disable_single_step()`.
- Dependencies: pt_regs flags, debugctl MSR access, LDT decoding when `CONFIG_MODIFY_LDT_SYSCALL`, remote memory read via `access_process_vm()`.
- Integration role: mediates debugger-facing stepping semantics across syscall boundaries and hardware debug state.
- Risks/study notes: logic must distinguish user-set TF from debugger-forced TF (`TIF_FORCED_TF`); block stepping is only safe when task cannot race running on another CPU; opcode scanning is heuristic and intentionally limited to TF-affecting cases.
