# Research: sources/bpf-next/rust/kernel/str/parse_int.rs

Source group: `group-004167-dddd0d7de89f`
Grouped report: `Docs/researches/groups/group-004167-dddd0d7de89f_research.md`

## `sources/bpf-next/rust/kernel/str/parse_int.rs`
- Purpose: integer parsing trait for `BStr` inputs, including optional sign and kernel-style radix prefixes.
- Important symbols: `ParseInt`, sealed `private::FromStrRadix`, helper `strip_radix`, macro `impl_parse_int!` for signed/unsigned fixed-width and pointer-sized integers.
- Integration/risk/study notes: accepts `0x`/`0o`/`0b` and leading-zero octal semantics to match kernel expectations. Negative parsing routes through `u64` then `from_u64_negated`, so boundary handling is explicit; all parse failures collapse to `EINVAL`.
