# Research: sources/bpf-next/rust/pin-init/internal/src/init.rs

Source group: `group-004169-7204f36161a5`
Grouped report: `Docs/researches/groups/group-004169-7204f36161a5_research.md`

## `sources/bpf-next/rust/pin-init/internal/src/init.rs`
Core parser/expander for `init!` and `pin_init!`: parses optional `&this in`, field initializers (`:`, `<-`, `_:{}`), optional `..Zeroable::init_zeroed()`, and trailing `? Error`, then generates closure-based initialization with per-field `DropGuard`s and compile-time field/alignment checks. It depends on internal `HasPinData`/`HasInitData`, `DiagCtxt`, and `syn`; risks are concentrated in the many unsafe codegen assumptions, strict zeroing-trailer syntax, and the fact that initializer field order is semantically significant.
