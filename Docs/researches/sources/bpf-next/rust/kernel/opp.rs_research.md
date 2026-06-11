# Research: sources/bpf-next/rust/kernel/opp.rs

Source group: `group-004166-009ce0a5fc64`
Grouped report: `Docs/researches/groups/group-004166-009ce0a5fc64_research.md`

## `sources/bpf-next/rust/kernel/opp.rs`
- Purpose: Rust wrapper over Linux OPP (Operating Performance Points) APIs for device power/performance tables, dynamic OPP creation, search, configuration, and optional cpufreq integration.
- Important symbols: unit wrappers `MicroVolt`/`MicroWatt`, dynamic OPP `Data` and RAII `Token`, `SearchType`, `ConfigOps` vtable trait, `Config<T>` builder returning `ConfigToken`, refcounted `Table`, refcounted `OPP`, and `FreqTable` behind `CONFIG_CPU_FREQ`.
- Dependencies/integration: heavily FFI-driven through `bindings::dev_pm_opp_*`; integrates with `Device`, `ARef`, `Cpumask/CpumaskVar`, `cpufreq`, `CString`, `Opaque`, and kernel error helpers like `to_result`, `from_err_ptr`, `from_result`.
- Risks: lifetime and ownership are subtle. `Table` must balance table refs, OF table registration, cpumask-based registration, and optional energy-model registration in `Drop`; misuse of C-side ownership assumptions would leak or double-release. Callback bridges in `Config<T>` assume C passes valid pointers and that Rust closures do not capture ownership incorrectly.
- Study notes: `set_config` deliberately constrains the closure to `Fn` to prevent accidental moves of temporary C-string arrays. Search APIs encode exact/ceil/floor behavior distinctly, and some modes require extra inputs (`available` for exact frequency search, no exact mode for bandwidth search).
