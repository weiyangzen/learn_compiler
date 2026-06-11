# Research: sources/bpf-next/rust/kernel/module_param.rs

Source group: `group-004165-c26eaf83af98`
Grouped report: `Docs/researches/groups/group-004165-c26eaf83af98_research.md`

## `sources/bpf-next/rust/kernel/module_param.rs`
- Purpose: module parameter parsing/storage for Rust modules, with `ModuleParam`, `ModuleParamAccess<T>`, `KernelParam`, and generated `kernel_param_ops` statics for integer types.
- Important symbols: `set_param<T>` parses a C string into `T` and populates a `SetOnce<T>`; `ModuleParamAccess::value()` returns configured or default value; `make_param_ops!` emits one `kernel_param_ops` per supported type.
- Dependencies/integration: depends on `BStr`, `CStr`, `SetOnce`, `bindings::kernel_param`, and integer parsing traits; intended to be instantiated indirectly by the `module!` macro expansion.
- Risks/study notes: current design assumes read-only/no-sysfs-readable parameters and leans on that for exclusive initialization-time access; `ModuleParam` is constrained to `Copy` to avoid teardown unsoundness; repeated population returns `EEXIST`.
