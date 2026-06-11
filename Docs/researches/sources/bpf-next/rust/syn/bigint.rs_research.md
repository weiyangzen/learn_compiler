# Research: sources/bpf-next/rust/syn/bigint.rs

Source group: `group-004170-b9da32e95c46`
Grouped report: `Docs/researches/groups/group-004170-b9da32e95c46_research.md`

## `sources/bpf-next/rust/syn/bigint.rs`
- Purpose: tiny decimal big-integer utility for `LitInt::base10_digits()`-style conversions, storing digits little-endian in `Vec<u8>` and supporting `AddAssign<u8>` and `MulAssign<u8>`.
- Integration: independent helper with minimal dependencies (`std::ops`); optimized for repeated multiply-add in small bases up to 16, not for general arithmetic.
- Risks / study notes: invariants are implicit in comments (`increment < 16`, `base <= 16`); `reserve_two_digits` is a targeted capacity trick, so this is specialized numeric plumbing, not a reusable bigint implementation.
