# Research: sources/binutils-gdb/gdb/riscv-fbsd-tdep.c

Source group: `group-000348-6c35ba7bdb22`
Grouped report: `Docs/researches/groups/group-000348-6c35ba7bdb22_research.md`

## `sources/binutils-gdb/gdb/riscv-fbsd-tdep.c`
- Purpose: FreeBSD-specific RISC-V ABI layer: regset/corefile layout, signal-trampoline unwinding, TLS lookup, shared-library setup, and OSABI registration.
- Important symbols/configuration: `riscv_fbsd_gregmap` and `riscv_fbsd_fpregmap` describe FreeBSD register ordering; exported `riscv_fbsd_gregset`/`riscv_fbsd_fpregset` back native/corefile access; `riscv_fbsd_iterate_over_regset_sections` emits `.reg` and `.reg2`; `riscv_fbsd_sigframe_init` reconstructs saved registers from `sigframe`/`ucontext` offsets and checks `_MC_FP_VALID`; `riscv_fbsd_get_thread_local_address` derives DTV address from `%tp`.
- Dependencies: relies on generic FreeBSD hooks (`fbsd_init_abi`, `fbsd_get_thread_local_address`), RISC-V helpers (`riscv_isa_xlen`, `riscv_supply_regset`, register numbers), trampoline infrastructure, SVR4 solib/TLS support, and raw target memory reads.
- Integration role: this is the main FreeBSD RISC-V architecture adapter registered via `gdbarch_register_osabi`; native code, corefiles, unwinding, TLS, and solib handling all route through it.
- Risks/study notes: several offsets are hard-coded (`RISCV_SIGFRAME_UCONTEXT_OFFSET`, `RISCV_UCONTEXT_MCONTEXT_OFFSET`), so kernel/libc layout drift would break unwinding. The trampoline matcher works around mixed 16/32-bit instructions by pretending instruction size is 16 bits and splitting 32-bit instructions into two slots; that is subtle and worth preserving carefully.
