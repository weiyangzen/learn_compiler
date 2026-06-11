# Research: sources/bpf-next/rust/kernel/print.rs

Source group: `group-004166-009ce0a5fc64`
Grouped report: `Docs/researches/groups/group-004166-009ce0a5fc64_research.md`

## `sources/bpf-next/rust/kernel/print.rs`
- Purpose: printk bridge and logging macro implementation for Rust code, plus a lightweight “once” primitive for print-once behavior.
- Important symbols: exported C callback `rust_fmt_argument` for `%pA`, `format_strings` compile-time generator for fixed `_printk` format strings, hidden `call_printk`/`call_printk_cont`, macros `print_macro!`, `pr_*`, `pr_cont!`, `OnceLite`, `do_once_lite!`, and `pr_*_once!`.
- Dependencies/integration: depends on kernel `_printk`, `RawFormatter`, Rust formatting machinery, and a custom `Atomic<State>` with relaxed ordering. Logging macros also depend on `crate::__LOG_PREFIX` supplied by module definitions.
- Risks: soundness around `rust_fmt_argument` and `call_printk` is FFI-sensitive; they assume fixed format strings and valid module-name pointers. `OnceLite` explicitly provides only execution uniqueness, not completion visibility/synchronization beyond relaxed atomic state updates.
- Study notes: the compile-time fixed-format-string generation avoids stack-built strings and enforces the exact `%s: %pA` / `%pA` layouts expected by the C side. `pr_debug!` is gated by `cfg!(debug_assertions)` rather than dynamic debug.
