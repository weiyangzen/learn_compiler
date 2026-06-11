# Research: sources/bpf-next/arch/s390/kernel/runtime_instr.c

Source group: `group-000869-2e0364a52806`
Grouped report: `Docs/researches/groups/group-000869-2e0364a52806_research.md`

## `sources/bpf-next/arch/s390/kernel/runtime_instr.c`
Purpose: implements the `s390_runtime_instr` syscall and task-lifetime cleanup for s390 runtime instrumentation (RI).

- `runtime_instr_empty_cb` is a zeroed control block used to disable RI by loading it into hardware.
- `runtime_instr_release()` frees a task’s RI control block; `disable_runtime_instr()` additionally loads the empty CB, clears the task pointer, and removes `PSW_MASK_RI` from current regs to avoid specification exceptions.
- `init_runtime_instr_cb()` fills the default control-block policy: range end `0xfff`, user+kernel enabled, problem-state/control flags set, page default access key, and valid bit.
- `SYSCALL_DEFINE2(s390_runtime_instr, command, signum)` supports only START and STOP. START allocates or reinitializes the current task’s RI CB, then loads it under `preempt_disable()`. STOP disables and frees it.
- The `signum` parameter is intentionally ignored for compatibility, but the comment records historical semantics.
- Risks: RI enablement is live hardware state; failure to clear the RI PSW bit when disabling would fault returning userspace.
