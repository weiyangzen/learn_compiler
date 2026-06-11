# Research: sources/bpf-next/arch/alpha/include/uapi/asm/ptrace.h

Source group: `group-000677-60ec0ffad3b1`
Grouped report: `Docs/researches/groups/group-000677-60ec0ffad3b1_research.md`

## `sources/bpf-next/arch/alpha/include/uapi/asm/ptrace.h`
- Purpose: defines the user-visible Alpha trap-frame ABI. `struct pt_regs` is the minimal syscall/exception save area; `struct switch_stack` is an extension used by signal/context-switch code.
- Dependencies/integration/risk/study notes: tightly coupled to low-level entry code and generated offsets (`ps` location is used as `SP_OFF` in assembly). ABI risk is high: field order, PAL-saved `trap_a*`, the alignment pad, and the `__KERNEL__`-gated FP array in `switch_stack` cannot change without breaking debuggers, signal frames, or ptrace consumers.
