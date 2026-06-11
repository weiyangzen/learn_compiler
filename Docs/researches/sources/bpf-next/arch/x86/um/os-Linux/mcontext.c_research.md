# Research: sources/bpf-next/arch/x86/um/os-Linux/mcontext.c

Source group: `group-000954-806edfc4eb51`
Grouped report: `Docs/researches/groups/group-000954-806edfc4eb51_research.md`

## `sources/bpf-next/arch/x86/um/os-Linux/mcontext.c`
Purpose: translates between host `ucontext_t`/`mcontext_t` and UML `uml_pt_regs`, including FP/XSTATE save/restore and seccomp stub synchronization data. Important symbols: `get_regs_from_mc()`, `get_mc_from_regs()`, `get_stub_state()`, `set_stub_state()`, `get_fpstate()`, `mc_set_rip()`. Dependencies: host libc mcontext layouts, x86 sigcontext/fpstate types, generated offsets, `host_fp_size`, stub shared data. Integration role: core bridge for signal delivery, ptrace stubs, and seccomp-assisted execution. Risks/study notes: this is ABI-dense and bitness-sensitive; XSTATE magic validation and 32-bit legacy i387 conversions are major correctness points.
