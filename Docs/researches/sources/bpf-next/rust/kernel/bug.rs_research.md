# Research: sources/bpf-next/rust/kernel/bug.rs

Source group: `group-004162-3c6c4ffe1447`
Grouped report: `Docs/researches/groups/group-004162-3c6c4ffe1447_research.md`

## `sources/bpf-next/rust/kernel/bug.rs`
Purpose: configuration-sensitive macros for Linux WARN/BUG metadata emission from Rust.
Important symbols: multiple `warn_flags!` definitions selected by arch/config, `bugflag_taint`, and public `warn_on!`.
Dependencies/integration: uses inline asm plus generated architecture-specific snippets on most architectures, falls back to `warn_slowpath_fmt` on UML and `WARN_ON(true)` on ARM/LoongArch. Integrates with kernel tainting via `TAINT_WARN`.
Risks/study notes: behavior is highly config-dependent; `warn_on!` returns the evaluated condition like C `WARN_ON`. The asm variants are about encoding metadata into the expected ELF sections, not runtime formatting.
