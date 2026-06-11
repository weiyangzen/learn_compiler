# Research: sources/binutils-gdb/gdb/ppc-linux-tdep.c

Source group: `group-000337-ad0454975c37`
Grouped report: `Docs/researches/groups/group-000337-ad0454975c37_research.md`

## `sources/binutils-gdb/gdb/ppc-linux-tdep.c`
- Purpose: main GNU/Linux PowerPC OSABI layer for GDB. It binds Linux-specific ABI rules, regset layouts, sigtramp unwinding, PLT/trampoline skipping, core-note handling, TLS lookup, process record/replay, and target-description registration for 32-bit/64-bit PPC.
- Important symbols/config:
  - `ppc_linux_memory_remove_breakpoint`: Linux/PPC-specific breakpoint removal that only restores shadow bytes if the trap instruction is still present, protecting self-modifying/PLT-initialized code.
  - `ppc_linux_return_value`: 32-bit Linux struct return override; all structs/unions return in memory except 8/16-byte vectors.
  - `ppc_skip_trampoline_code`, `ppc_linux_ilp32_svr4_solib_ops::in_dynsym_resolve_code`: PLT and resolver detection for 32-bit Linux.
  - Many `regcache_map_entry`/`regset` objects define Linux ptrace/core layouts for GPR/FPR/VMX/VSX/PPR/DSCR/TAR/EBB/PMU/HTM and checkpointed HTM notes.
  - `ppc_linux_iterate_over_regset_sections`, `ppc_linux_core_read_description`: emit and infer ELF core-note sections based on visible target features.
  - `ppc_linux_init_abi`: central hook installer; sets long-double behavior, syscall XML, solib ops, TLS methods, record/replay hooks, displaced stepping, trap/orig_r3 extra regs, etc.
- Dependencies: heavily layered on `ppc-tdep.h`, `ppc64-tdep.h`, Linux/SVR4 solib code, target descriptions from `features/rs6000/*.c`, regcache/regset helpers, TLS helpers, record/replay, DWARF/frame unwind, and ELF/BFD APIs.
- Integration role: this is the Linux-facing glue between generic PowerPC register/ABI machinery and GDB’s per-OS `gdbarch` hooks. `INIT_GDB_FILE` registers the OSABI for `bfd_arch_powerpc`, `bfd_mach_ppc64`, and `bfd_arch_rs6000`, then initializes multiple Linux target descriptions.
- Risks:
  - Very large manual ABI matrix with many hardcoded offsets/sizes and kernel note layouts; easy to regress.
  - `if (tdep->ppc_ctar_regnum)` uses truthiness instead of a sentinel check like `!= -1`; with `-1`-as-absent conventions elsewhere, this is error-prone.
  - `ppc_canonicalize_syscall` is a hand-maintained syscall remap table with architecture/version assumptions.
  - Signal trampoline offsets and TLS constants are hardcoded and libc/kernel sensitive.
- Study notes: read this file as feature clusters: breakpoint handling, return ABI, PLT skipping, regset definitions, sigtramp unwinding, syscall/process-record, ELFv2/symbol tweaks, TLS, then `ppc_linux_init_abi`.
