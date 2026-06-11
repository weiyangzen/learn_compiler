# Research: sources/bpf-next/arch/sparc/math-emu/math_32.c

Source group: `group-000895-46624281c99c`
Grouped report: `Docs/researches/groups/group-000895-46624281c99c_research.md`

## `sources/bpf-next/arch/sparc/math-emu/math_32.c`
32-bit SPARC software FPU emulation entrypoints. `do_mathemu()` drains the trapped FP queue or emulates a precise faulting instruction, while `do_one_mathemu()` decodes SPARC FPop opcodes, validates register alignment/width, unpacks operands through soft-fp macros, executes the operation, writes back results, and uses `record_exception()` to update `fsr` trap/accumulated exception bits.

Dependencies include task-thread FP state, `perf_sw_event()`, `get_user()`, and soft-fp headers plus local `sfp-util_32.h`. Integration role is precise architectural fallback for unsupported FP instructions; major study points are the `TYPE(...)` encoding, V8 register-alignment checks for double/quad ops, and exception semantics encoded in `FSR_TEM/AEXC/CEXC`.
