# Research: sources/bpf-next/arch/riscv/lib/csum.c

Source group: `group-000861-1ba7c6c90fa6`
Grouped report: `Docs/researches/groups/group-000861-1ba7c6c90fa6_research.md`

## `sources/bpf-next/arch/riscv/lib/csum.c`
- Purpose and integration: checksum helpers, notably a 64-bit `csum_ipv6_magic()` and fast `do_csum()` paths with alignment-aware and no-alignment variants.
- Key symbols/config/deps/risks: uses `riscv_has_extension_likely(RISCV_ISA_EXT_ZBB)` and toolchain gates for ZBB folding sequences, plus KASAN explicit read checks. Study the over-read-on-alignment design: it is intentional, but only safe because unused bytes are masked out.
