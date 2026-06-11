# Research: sources/bpf-next/arch/riscv/kernel/signal.c

Source group: `group-000859-f6eed79f3421`
Grouped report: `Docs/researches/groups/group-000859-f6eed79f3421_research.md`

## `sources/bpf-next/arch/riscv/kernel/signal.c`
Implements signal frame construction/restoration for native RISC-V, including optional FP, vector, and user-CFI/shadow-stack context blocks. It also contains syscall-restart logic and exported minimum alternate-stack sizing computation.

Core data structure is `struct rt_sigframe`, whose `ucontext` embeds `sigcontext` plus extension headers. `setup_sigcontext()` writes GPRs, FP state, then iterates `arch_ext_list[]` containing `RISCV_V_MAGIC` and `RISCV_ZICFISS_MAGIC` save callbacks. `restore_sigcontext()` parses extension headers until `END_MAGIC`, validating sizes against `riscv_v_sc_size` and `riscv_zicfiss_sc_size`. `setup_rt_frame()` points `regs->ra` at the VDSO `rt_sigreturn` trampoline under MMU builds and mirrors `ra` into `t0` when shadow stack is enabled.

Integration role is between generic signal delivery and RISC-V register/extension state. Main risks are strict user ABI layout and extension parsing robustness: bad reserved words, wrong header sizes, or malformed shadow-stack restore tokens all force failure and eventual `SIGSEGV`.
