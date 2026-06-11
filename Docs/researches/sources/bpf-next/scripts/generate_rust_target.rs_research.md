# Research: sources/bpf-next/scripts/generate_rust_target.rs

Source group: `group-004187-c948c2d8fed4`
Grouped report: `Docs/researches/groups/group-004187-c948c2d8fed4_research.md`

## `sources/bpf-next/scripts/generate_rust_target.rs`
- Purpose: emits a custom rustc target-spec JSON derived from kernel config.
- Important symbols: lightweight JSON value model (`Value`, `TargetSpec`), `KernelConfig::from_stdin()`, `KernelConfig::has()`, and `rustc_version_atleast()`.
- Architecture handling: explicitly supports custom emission mainly for `X86_64` and UML `X86_32`; it panics for ARM/ARM64/RISCV/LOONGARCH with comments that built-in targets should be used or the arch is unsupported.
- Config-driven features: sets ABI, data layout, target features, retpoline/SLS hardening flags, sanitizers, pointer width encoding differences across rustc versions, and optional big-endian override.
- Risks/study notes: the serializer intentionally omits general JSON escaping, so it is only safe because values are tightly controlled. The program expects every non-comment input line to contain `=`.
