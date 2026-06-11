# Research: sources/bpf-next/arch/arm/lib/call_with_stack.S

Source group: `group-000696-1236501a94fe`
Grouped report: `Docs/researches/groups/group-000696-1236501a94fe_research.md`

## `sources/bpf-next/arch/arm/lib/call_with_stack.S`
Implements `call_with_stack(fn, arg, sp)`: switch to a supplied stack, call the function, then restore the original frame/stack. The code has separate unwind/frame-pointer annotations for GCC frame-pointer unwinding versus generic EABI unwinding, and `unwind.c` special-cases this symbol because it intentionally jumps stacks. Integration role is controlled stack pivoting for kernel helpers; risk is inherently high because unwind metadata and frame layout must match exactly.
