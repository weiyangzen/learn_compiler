# Research: sources/bpf-next/scripts/checksyscalls.sh

Source group: `group-004184-1744bc0b8453`
Grouped report: `Docs/researches/groups/group-004184-1744bc0b8453_research.md`

## `sources/bpf-next/scripts/checksyscalls.sh`
- Purpose: checks whether the current architecture exposes the expected syscall set relative to `arch/x86/entry/syscalls/syscall_32.tbl`, excluding known legacy or intentionally absent calls.
- Important symbols/config: `reference_table` points to the i386 syscall table; `ignore_list()` emits a generated C header full of `__IGNORE_*` macros conditioned on config/macros like `CONFIG_MMU`, `BITS_PER_LONG`, `__ARCH_WANT_*`; `syscall_list()` emits `#warning` probes for missing `__NR_*`.
- Dependencies/integration: pipes generated C into the provided compiler command (`$* -E -x c -`), so it relies on asm headers and the target compiler/preprocessor setup; appends dependency info to `DEPFILE` for fixdep.
- Risks: correctness depends on preprocessing environment matching the target arch/config; reference baseline is intentionally x86-32-centric, so ignore maintenance is critical to avoid false positives.
- Study notes: this is a compile-time compatibility probe, not a runtime syscall tester.
