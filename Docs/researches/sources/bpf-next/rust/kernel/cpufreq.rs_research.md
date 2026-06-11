# Research: sources/bpf-next/rust/kernel/cpufreq.rs

Source group: `group-004162-3c6c4ffe1447`
Grouped report: `Docs/researches/groups/group-004162-3c6c4ffe1447_research.md`

## `sources/bpf-next/rust/kernel/cpufreq.rs`
Purpose: comprehensive Rust binding for cpufreq drivers, policies, tables, relations, and driver registration.
Important symbols: `Relation`, `PolicyData`, `Table`/`TableIndex`, `TableBuilder`/`TableBox`, `Policy`, `Driver` trait, and `Registration<T>` with a generated `bindings::cpufreq_driver` vtable. `Policy` exposes many direct field wrappers (`min/max/cur`, freq table, CPU mask, fast-switch flags, transition latency, private data).
Dependencies/integration: ties together `clk::Hertz`, `cpu::CpuId`, `cpumask`, `Device`, `ForeignOwnable`, `devres`, and many cpufreq C helpers. `Registration::new_foreign_owned` lets platform drivers bind cpufreq lifetime to device resources.
Risks/study notes: many APIs are thin field-level wrappers over mutable C structs, so lifetime assumptions matter more than logic. `Policy::set_clk` and `Policy::set_freq_table` are unsafe because C keeps borrowed raw pointers; `set_data`/`clear_data` govern driver private ownership and must stay paired with init/exit callbacks.
