# Research: sources/bpf-next/rust/kernel/cpu.rs

Source group: `group-004162-3c6c4ffe1447`
Grouped report: `Docs/researches/groups/group-004162-3c6c4ffe1447_research.md`

## `sources/bpf-next/rust/kernel/cpu.rs`
Purpose: CPU identity helpers and CPU-device lookup.
Important symbols: `nr_cpu_ids()`, `CpuId` with checked/unchecked constructors, `CpuId::current()`, conversions to `u32`/`i32`, and unsafe `from_cpu`.
Dependencies/integration: reads either constant `NR_CPUS` or runtime `bindings::nr_cpu_ids`; `from_cpu` bridges into device-core `Device` using `get_cpu_device`.
Risks/study notes: `CpuId::current()` is explicitly unstable with respect to migration/preemption. `from_cpu` is unsafe because CPU-device memory is not freed on hot-unplug, so lifetime issues shift to the caller.
