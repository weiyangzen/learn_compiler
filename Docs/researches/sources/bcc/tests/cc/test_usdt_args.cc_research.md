# Research: sources/bcc/tests/cc/test_usdt_args.cc

Source group: `group-000077-2e209b531abb`
Grouped report: `Docs/researches/groups/group-000077-2e209b531abb_research.md`

## `sources/bcc/tests/cc/test_usdt_args.cc`
- Purpose: architecture-specific parser tests for USDT argument syntax.
- Important symbols/config: overloaded `verify_register(...)` helpers inspect parsed `USDT::Argument` fields such as `constant`, `base_register_name`, `deref_offset`, `deref_ident`, `index_register_name`, and `scale`.
- Dependencies: `usdt.h`, Catch2, `std::experimental::optional`; code paths vary across `aarch64`, `loongarch64`, `powerpc64`, `s390x`, `riscv`, `x86_64`.
- Integration role: regression suite for assembly-operand parsing used when materializing probe arguments into BPF-accessible form.
- Risks/study notes: coverage is architecture-fragmented; unsupported architectures compile out entirely, so portability depends on parser parity elsewhere.
