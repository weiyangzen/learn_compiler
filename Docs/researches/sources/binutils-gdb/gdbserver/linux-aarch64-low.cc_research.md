# Research: sources/binutils-gdb/gdbserver/linux-aarch64-low.cc

Source group: `group-000405-8f9940ee7eb6`
Grouped report: `Docs/researches/groups/group-000405-8f9940ee7eb6_research.md`

## `sources/binutils-gdb/gdbserver/linux-aarch64-low.cc`
- Main AArch64/Linux gdbserver backend: target class implementation, register-set setup, breakpoint/watchpoint handling, signal/thread/TLS helpers, fast tracepoint jump-pad generation, and expression-bytecode emission.
- Important architecture-facing pieces: `aarch64_target` overrides for PC/breakpoints/range stepping/syscalls/memory tagging; feature-driven regset table (`NT_PRSTATUS`, `NT_FPREGSET`, `NT_ARM_SVE`, `NT_ARM_ZA`, `NT_ARM_ZT`, PAC, MTE, TLS, GCS, FPMR); target-description selection via `aarch64_linux_read_description(features)` or AArch32 compat; and `arch_process_info::debug_reg_state` for hardware bp/wp mirrors.
- Fast tracepoint support is substantial: it emits AArch64 instructions programmatically, relocates PC-relative instructions, saves/restores GPR/FPR/system state, spins on a shared lock, calls the collector, and exposes an `emit_ops` implementation for expression compilation.
- Depends on many nat/arch helpers: ptrace/hwcap/SVE/ZA/ZT/GCS/MTE/TLS support, ARM compat helpers, pointer-auth masking, tracepoint machinery, instruction encoder/relocator, and shared inferior/thread globals.
- Risks/study notes: this file mixes 64-bit and 32-bit inferior support, so many code paths branch on target description width; register-set availability and sizes are runtime-mutated from hwcap data; fast-trace relocation only succeeds for patterns understood by the instruction visitor; watchpoint stopped-address matching strips top-byte/PAC bits before comparison.
