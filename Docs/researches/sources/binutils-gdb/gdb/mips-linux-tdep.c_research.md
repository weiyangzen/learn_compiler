# Research: sources/binutils-gdb/gdb/mips-linux-tdep.c

Source group: `group-000331-9266fdea9766`
Grouped report: `Docs/researches/groups/group-000331-9266fdea9766_research.md`

## `sources/binutils-gdb/gdb/mips-linux-tdep.c`
- Purpose: Linux/MIPS ABI layer for GDB, handling ELF/core regsets, signal trampolines, longjmp recovery, shared-library resolver detection, signal number translation, syscall decoding, and OS ABI registration.
- Important symbols: `mips_supply_gregset`/`mips_fill_gregset` for 32-bit gregsets; `mips64_supply_gregset`/`mips64_fill_gregset` and `mips64_supply_fpregset`/`mips64_fill_fpregset` for 64-bit-style Linux regsets; `mips_linux_iterate_over_regset_sections` publishes `.reg`/`.reg2`.
- ABI-specific control flow: `mips_linux_init_abi` switches on `MIPS_ABI_O32/N32/N64` to install longjmp readers, solib ops, sigtramp unwinders, quad-precision `long double` settings, and XML syscall tables; it also reserves `MIPS_RESTART_REGNUM` in target-described register sets.
- Signal/unwinder support: multiple `tramp_frame` definitions cover standard MIPS and microMIPS, O32 and N32/N64 layouts; `mips_linux_o32_sigframe_init` and `mips_linux_n32n64_sigframe_init` hard-code kernel `sigcontext` field offsets, including DSP extensions and restart-register handling.
- Shared-library integration: `mips_linux_in_dynsym_stub` recognizes lazy-binding stubs either by `.MIPS.stubs` membership or instruction pattern; `mips_linux_svr4_solib_ops` extends Linux SVR4 solib ops to treat those stubs as resolver code; `mips_linux_skip_resolver` also special-cases `__dl_runtime_resolve`.
- Signal/syscall mapping: `mips_gdb_signal_to_target` and `mips_gdb_signal_from_target` reconcile Linux/MIPS nonstandard signal numbering, especially realtime ranges; `mips_linux_get_syscall_number` reads `$v0`; `mips_linux_syscall_next_pc` special-cases sigreturn syscalls.
- Dependencies: MIPS core arch helpers, Linux/glibc/SVR4 ABI hooks, target descriptions from generated `features/*.c`, regset interfaces, and tramp-frame/trad-frame unwinding infrastructure.
- Risks: many offsets encode historical kernel layouts and compatibility quirks; FP regset code assumes kernel `ptrace`/core layout conventions that changed repeatedly on MIPS I; resolver stub detection relies on fixed instruction sequences and may miss alternative linker output.
- Study notes: this is the main semantic hub for Linux/MIPS support. If investigating register corruption or unwind bugs, the regset pack/unpack functions and sigframe offset tables are the first places to compare against kernel ABI definitions.
