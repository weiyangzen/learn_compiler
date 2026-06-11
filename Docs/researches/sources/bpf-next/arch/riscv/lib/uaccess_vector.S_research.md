# Research: sources/bpf-next/arch/riscv/lib/uaccess_vector.S

Source group: `group-000861-1ba7c6c90fa6`
Grouped report: `Docs/researches/groups/group-000861-1ba7c6c90fa6_research.md`

## `sources/bpf-next/arch/riscv/lib/uaccess_vector.S`
- Purpose and integration: vectorized usercopy inner loops used by the C helper and assembly trampolines when vector usercopy is enabled.
- Key symbols/config/deps/risks: `vsetvli` chooses byte elements with `m8`, `vle8.v`/`vse8.v` are exception-wrapped, and the store-fault fixup consults `CSR_VSTART` to compute residual bytes. This file is ABI-relevant because partial-progress accounting must match scalar fallback expectations.
