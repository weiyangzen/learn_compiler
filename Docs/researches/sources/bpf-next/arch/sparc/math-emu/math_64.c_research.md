# Research: sources/bpf-next/arch/sparc/math-emu/math_64.c

Source group: `group-000895-46624281c99c`
Grouped report: `Docs/researches/groups/group-000895-46624281c99c_research.md`

## `sources/bpf-next/arch/sparc/math-emu/math_64.c`
64-bit SPARC math emulator with broader opcode coverage and more architectural state handling. `do_mathemu()` fetches the trapped instruction from `regs->tpc`, distinguishes FPOP1/FPOP2, handles UltraSPARC conditional `fmovq` forms, validates trap type vs. `illegal_insn_trap`, reads/writes `struct fpustate`, advances PCs on success, and delegates exception recording to `record_exception()` against `current_thread_info()->xfsr[0]`.

It depends on `fpumacro.h`, register-window/user-stack access helpers, soft-fp, and sun4u/sun4v thread flags like `FPRS_DL/FPRS_DU/FPRS_FEF`. Risks are high around 32-bit compat handling, conditional move decoding, lazy-FPU save bits, and the distinction between illegal-instruction traps and unfinished/unimplemented FP traps.
