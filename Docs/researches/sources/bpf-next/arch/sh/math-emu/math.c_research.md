# Research: sources/bpf-next/arch/sh/math-emu/math.c

Source group: `group-000883-6d54a3331d84`
Grouped report: `Docs/researches/groups/group-000883-6d54a3331d84_research.md`

## `sources/bpf-next/arch/sh/math-emu/math.c`
- Purpose: software emulation for SH FPU instructions, operating on saved per-thread soft-FPU state.
- Important symbols: extensive register/FPSCR access macros; arithmetic/comparison helpers like `fadd`, `fsub`, `fmul`, `fdiv`, `fcmp_*`; move/conversion ops; decoder tables `fnxd[]` and `fnmx[]`; public `do_fpu_inst()`.
- Dependencies/integration: called from reserved/illegal-slot trap handling; uses soft-fp headers, `task->thread.xstate->softfpu`, perf emulation-fault accounting, and user memory accessors for FMOV/sysreg transfer forms.
- Risks/study notes: several instructions are stubs (`ftrv`, `fsqrt`, `fipr`, `fsca`, `fsrra`) that print and return success-like `0`; emulation correctness depends heavily on `FPSCR_PR/SZ/FR` bank-selection macros and endian packing helpers.
