# Research: sources/bpf-next/arch/arm/kernel/stacktrace.c

Source group: `group-000695-db9b3eb7c4b0`
Grouped report: `Docs/researches/groups/group-000695-db9b3eb7c4b0_research.md`

## `sources/bpf-next/arch/arm/kernel/stacktrace.c`
- Purpose: ARM stack walking and frame-pointer unwinding implementation, plus generic stack trace entry point.
- Important symbols/config: `unwind_frame()` under frame-pointer builds, `walk_stackframe()`, `arch_stack_walk()`, helper `frame_pointer_check()`, special handling for `call_with_stack`.
- Dependencies: entry-text detection, task stack helpers, optional kretprobe trampolines, `reboot.h` declaration for `call_with_stack`.
- Integration role: shared unwinder used by diagnostics, perf, `return_address()`, and generic stacktrace infrastructure.
- Risks: behavior differs between GCC-style and clang-style frame layouts; non-current task walking is refused on SMP without stronger guarantees; false-positive exception-frame detection is guarded but still delicate.
- Study notes: exception frames are represented by setting `ex_frame` and then pulling `ARM_pc` from a saved `pt_regs` on the next unwind step.
