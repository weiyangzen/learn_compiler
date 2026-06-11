# Research: sources/bpf-next/scripts/atomic/gen-atomic-fallback.sh

Source group: `group-004182-4908becf8cad`
Grouped report: `Docs/researches/groups/group-004182-4908becf8cad_research.md`

## `sources/bpf-next/scripts/atomic/gen-atomic-fallback.sh`
- Purpose: generates `include/linux/atomic/atomic-arch-fallback.h`, providing raw atomic wrappers that dispatch to arch primitives or synthesized fallback implementations.
- Important symbols: `gen_proto_order_variant()` is the core decision tree for choosing `arch_*`, relaxed/full-order fallbacks, or template-generated bodies; helper generators also emit `xchg`, `cmpxchg`, and `try_cmpxchg` macro fallback families.
- Dependencies/integration: sources `atomic-tbl.sh`, reads `atomics.tbl`, and includes `asm-generic/atomic64.h` when `CONFIG_GENERIC_ATOMIC64`.
- Risks/study notes: output correctness depends on arch symbol naming conventions like `arch_atomic_add_return_relaxed`. Missing templates intentionally become preprocessor errors. This file generates raw/no-instrumentation interfaces, not the public instrumented API.
