# Research: sources/bpf-next/include/linux/fault-inject.h

Source group: `group-003756-4d8288c50e83`
Grouped report: `Docs/researches/groups/group-003756-4d8288c50e83_research.md`

## `sources/bpf-next/include/linux/fault-inject.h`
- Purpose: generic kernel fault-injection control surface for allocators and subsystems.
- Important symbols: `struct fault_attr` captures probability/interval/count/ranges/filtering, `DECLARE_FAULT_ATTR`, `setup_fault_attr()`, `should_fail_ex()`, `should_fail()`, plus configfs/debugfs helpers and subsystem hooks like `should_fail_alloc_page()` and `should_failslab()`.
- Dependencies/integration: under `CONFIG_FAULT_INJECTION` it pulls in atomics, configfs, ratelimiting, debugfs/configfs support. Under disabled configs it provides no-op types and inline stubs.
- Risks/study notes: this is heavily Kconfig-polymorphic; object layout only exists when the feature is on. Study the initializer carefully: defaults like `times=1`, `interval=1`, `require_end=ULONG_MAX`, and disabled ratelimit are part of expected semantics.
