# Research: sources/bpf-next/rust/kernel/cpumask.rs

Source group: `group-004162-3c6c4ffe1447`
Grouped report: `Docs/researches/groups/group-004162-3c6c4ffe1447_research.md`

## `sources/bpf-next/rust/kernel/cpumask.rs`
Purpose: wrappers for borrowed `Cpumask` and owned `CpumaskVar`.
Important symbols: raw constructors, mutators `set`/`clear`, queries `test`, `empty`, `full`, `weight`, `copy`, and `CpumaskVar::{new_zero,new,try_clone}` with `Deref`/`DerefMut` to `Cpumask`.
Dependencies/integration: delegates to kernel cpumask C helpers and depends on `CpuId`; representation changes under `CONFIG_CPUMASK_OFFSTACK` between heap-backed pointer and inline storage.
Risks/study notes: naming differs from common kernel expectations because `set`/`clear` are non-atomic wrappers over `__cpumask_*` functions. `CpumaskVar::new` is unsafe because it may return uninitialized storage unless the caller initializes before use.
