# Research: sources/bpf-next/arch/arm/include/asm/ftrace.h

Source group: `group-000692-6d084011f515`
Grouped report: `Docs/researches/groups/group-000692-6d084011f515_research.md`

## `sources/bpf-next/arch/arm/include/asm/ftrace.h`
Purpose: ARM ftrace support declarations. Important symbols are `MCOUNT_ADDR`, `MCOUNT_INSN_SIZE`, `dyn_arch_ftrace`, Thumb-address adjustment in `ftrace_call_adjust()`, optional `return_address()` support, syscall-symbol matching quirks, and `prepare_ftrace_return()`. Depends on tracing configs, frame-pointer/unwind config, modules, and string comparison helpers; this header adapts generic tracing to ARM calling/Thumb conventions. Risks/study: symbol-name remapping for syscalls is arch-specific, and return-address support is intentionally disabled under some unwind configs.
