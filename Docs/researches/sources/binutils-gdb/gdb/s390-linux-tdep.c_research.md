# Research: sources/binutils-gdb/gdb/s390-linux-tdep.c

Source group: `group-000351-2d743f49322b`
Grouped report: `Docs/researches/groups/group-000351-2d743f49322b_research.md`

## `sources/binutils-gdb/gdb/s390-linux-tdep.c`
- Purpose: GNU/Linux target-dependent layer for s390/s390x above the generic s390 backend. Provides regset definitions for core/native use, Linux sigtramp unwinding, syscall decoding/recording, TLS DTV lookup, OSABI init, and process-record sizing tables.
- Important symbols/configuration:
  - Register-set maps and exported `regset`s: `s390_gregset`, `s390_fpregset`, `s390_last_break_regset`, `s390x_last_break_regset`, `s390_system_call_regset`, `s390_tdb_regset`, `s390_vxrs_*`, `s390_gs*`.
  - `s390_supply_tdb_regset`: invalidates TDB registers unless format byte is valid.
  - Core-note iteration: `s390_iterate_over_regset_sections`.
  - Core-description detection: `s390_core_read_description`.
  - Sigtramp unwinder: `s390_sigtramp_p`, `s390_sigtramp_frame_unwind_cache`, `s390_sigtramp_frame_unwind`.
  - Syscall support: `s390_linux_get_syscall_number`, `s390_canonicalize_syscall`, `s390_linux_syscall_record`.
  - Process record config: `s390_init_linux_record_tdep`.
  - TLS: `s390_linux_get_tls_dtv_addr`.
  - ABI init: `s390_linux_init_abi_any`, `_31`, `_64`.
- Dependencies/integration:
  - Shared by native code and core-file handling; header exports regsets and target descriptions.
  - Integrates with solib/tls (`svr4_tls_*`), reverse execution (`linux-record`, `record-full`), OSABI registration, and Linux syscall XML tables.
  - Includes generated target descriptions for multiple s390 feature combinations.
- Risks:
  - Several behaviors depend on exact Linux kernel/user ABI layouts: sigframe offsets, regset note sizes, TCB/DTV layout, syscall numbering/canonicalization.
  - Syscall canonicalization is a large manual mapping table; omissions or kernel drift affect reverse execution/recording correctness.
  - Core description inference combines note presence and HWCAP; mismatches in incomplete core files can select the wrong target description.
- Study notes:
  - This file is the architectural hub tying together native ptrace, core files, process record/replay, TLS, and Linux signal/syscall conventions.
  - The sigtramp unwinder is explicit layout decoding, not CFI-driven.
