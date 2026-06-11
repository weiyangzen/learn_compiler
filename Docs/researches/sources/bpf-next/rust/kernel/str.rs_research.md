# Research: sources/bpf-next/rust/kernel/str.rs

Source group: `group-004167-dddd0d7de89f`
Grouped report: `Docs/researches/groups/group-004167-dddd0d7de89f_research.md`

## `sources/bpf-next/rust/kernel/str.rs`
- Purpose: core string utilities for kernel Rust: byte strings (`BStr`), C-string extensions, owned `CString`, raw formatters, boolean parsing helpers, and related macros/tests.
- Important symbols: `BStr`, `b_str!`, `CStrExt`, `c_str!`, `CString`, `RawFormatter`, `Formatter`, `NullTerminatedFormatter`, `kstrtobool`, `kstrtobool_bytes`; includes KUnit tests for display/debug behavior.
- Integration/risk/study notes: many APIs rely on layout assumptions between `CStr` and `[u8]`, and on maintaining “exactly one trailing NUL” invariants for `CString`. `CString::try_from_fmt` uses a measure-then-write pass and explicitly rejects interior NULs; formatter types are useful for FFI buffers but differ on overflow behavior.
