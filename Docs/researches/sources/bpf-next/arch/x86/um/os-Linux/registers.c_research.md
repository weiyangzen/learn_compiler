# Research: sources/bpf-next/arch/x86/um/os-Linux/registers.c

Source group: `group-000954-806edfc4eb51`
Grouped report: `Docs/researches/groups/group-000954-806edfc4eb51_research.md`

## `sources/bpf-next/arch/x86/um/os-Linux/registers.c`
Purpose: host ptrace register-set discovery and FP register get/set helpers. Important symbols: `get_fp_registers()`, `put_fp_registers()`, `arch_init_registers()`, `host_fp_size`, `get_thread_reg()`. Dependencies: `PTRACE_GETREGSET/SETREGSET`, `NT_X86_XSTATE` fallback logic, `jmp_buf` layout, host libc register names. Integration role: initializes how much FP/XSTATE UML can mirror and provides low-level host register access. Risks/study notes: probes host support dynamically; uses a very large temporary mapping to let kernel report actual regset size.
