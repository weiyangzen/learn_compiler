# Research: sources/bpf-next/rust/kernel/regulator.rs

Source group: `group-004167-dddd0d7de89f`
Grouped report: `Docs/researches/groups/group-004167-dddd0d7de89f_research.md`

## `sources/bpf-next/rust/kernel/regulator.rs`
- Purpose: typestate wrapper for kernel regulator consumers, modeling enabled/disabled states and devres-managed “enable at bind time” helpers.
- Important symbols: `Regulator<State>`, `Enabled`, `Disabled`, `RegulatorState`, `IsEnabled`, transition methods `try_into_enabled`/`try_into_disabled`, helpers `devm_enable` and `devm_enable_optional`, plus `Voltage(i32)`.
- Integration/risk/study notes: depends on `device::Device`, `bindings::regulator_*`, and `ManuallyDrop` to transfer ownership across state transitions without double `put`; major risk is state/refcount mismatch causing unbalanced `regulator_disable`/`regulator_put`. `IsEnabled` is implemented only for `Disabled`, so `is_enabled()` is available for handles that do not own an enable ref, not for `Enabled`.
