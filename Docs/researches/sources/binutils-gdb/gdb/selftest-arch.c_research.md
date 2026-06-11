# Research: sources/binutils-gdb/gdb/selftest-arch.c

Source group: `group-000353-8ef49a53913c`
Grouped report: `Docs/researches/groups/group-000353-8ef49a53913c_research.md`

## `sources/binutils-gdb/gdb/selftest-arch.c`
Purpose: generates GDB selftests that run once per known `gdbarch`, behind `#if GDB_SELF_TEST`.

Important symbols: `skip_arch` hard-codes excluded PowerPC variants due to `PR 19797`; `foreach_arch_test_generator` enumerates `gdbarch_printable_names()`, builds `gdbarch_info` via `bfd_scan_arch`, wraps each test in a lambda, and synthesizes stable test IDs; `register_test_foreach_arch` plugs the generator into the selftest registry; `reset` clears register/frame caches; `selftest_skip_warning_arch` suppresses known noisy architectures.

Dependencies: `gdbsupport/selftest.h`, `selftest-arch.h`, `arch-utils.h`, `gdbarch_find_by_info`, `registers_changed`, `reinit_frame_cache`, `bfd_scan_arch`, and `gdbarch_bfd_arch_info`.

Integration role: this is infrastructure for architecture-wide regression coverage. Test authors register one callback and get per-arch instantiations automatically, with cache reset after each run.

Risks: skipped architectures are manually curated and may hide regressions indefinitely; ID-generation logic depends on `bfd_arch_info->arch_name` and printable names staying consistent; lambdas capture `info` by value, so any future non-trivial lifetime in `gdbarch_info` would matter.

Study notes: pay attention to how duplicate-ish names are normalized (`arm::arm`, `avr::avr:1` avoidance). This file is a good entry point for GDB’s selftest registration pattern.
