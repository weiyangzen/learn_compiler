# Research: sources/binutils-gdb/gdbserver/linux-x86-low.cc

Source group: `group-000409-30d614488096`
Grouped report: `Docs/researches/groups/group-000409-30d614488096_research.md`

## `sources/binutils-gdb/gdbserver/linux-x86-low.cc`
- Purpose: Main Linux x86/x86-64 `gdbserver` backend. It handles register regsets, TLS state, break/watchpoints, syscall trapping, XML/non-XML target descriptions, fast tracepoints, and in-process agent code emission.
- Important symbols/configuration: `x86_target`; `i386_regmap` and `x86_64_regmap`; `x86_regsets` covering `PTRACE_GETREGS`, `NT_X86_XSTATE`, `NT_X86_SHSTK`, FP/FPX sets; `use_xml`; hardwired no-XML target descriptions; `x86_breakpoint = 0xCC`; per-process `arch_process_info::debug_reg_state`.
- Dependencies: heavy coupling to `linux-low.h`, `x86-low.h`, `i387-fp.h`, xstate helpers, Linux nat debug-register/TLS helpers, target-description builders, tracepoint/agent-expression infrastructure, and ptrace constants like `PTRACE_ARCH_PRCTL`.
- Integration role: `low_arch_setup` selects `current_process()->tdesc` through `x86_linux_read_description`; `get_regs_info` switches between i386 and amd64 register access based on thread tdesc; `process_qsupported` flips XML support and forces `regcache_release` plus per-process re-setup; watchpoints delegate to `x86_linux_dregs`; `fetch_registers`/`store_registers` add i386 TLS pseudo-register support.
- Fast tracepoints: `install_fast_tracepoint_jump_pad` builds architecture-specific trampolines/jump pads in raw machine code, while `emit_ops` exposes a mini codegen backend used by agent expressions.
- Risks: large amount of architecture bifurcation on `__x86_64__` and runtime tdesc width; offset-sensitive handwritten opcodes are fragile; some emitter ops intentionally set `emit_error = 1`; runtime regset sizing depends on `have_ptrace_getregset` discovery and xsave layout caching.
- Study notes: read in layers: register transport, TLS helpers, break/watchpoint plumbing, target-description negotiation, then fast tracepoint machinery. `is_64bit_tdesc(current_thread)` is the core biarch switch.
