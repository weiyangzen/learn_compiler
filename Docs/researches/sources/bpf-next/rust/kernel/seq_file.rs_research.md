# Research: sources/bpf-next/rust/kernel/seq_file.rs

Source group: `group-004167-dddd0d7de89f`
Grouped report: `Docs/researches/groups/group-004167-dddd0d7de89f_research.md`

## `sources/bpf-next/rust/kernel/seq_file.rs`
- Purpose: minimal seq_file wrapper to let Rust code format into kernel seq files using standard formatting syntax.
- Important symbols: `SeqFile::from_raw`, `SeqFile::call_printf`, and exported `seq_print!` macro.
- Integration/risk/study notes: depends on `bindings::seq_printf` and `%pA` formatting of `fmt::Arguments`; `NotThreadSafe` intentionally prevents `Send`. Safety is mostly about exclusive thread access to the underlying `struct seq_file`.
