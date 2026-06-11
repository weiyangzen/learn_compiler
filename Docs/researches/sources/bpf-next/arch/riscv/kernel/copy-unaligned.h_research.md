# Research: sources/bpf-next/arch/riscv/kernel/copy-unaligned.h

Source group: `group-000858-9abff3e8fb08`
Grouped report: `Docs/researches/groups/group-000858-9abff3e8fb08_research.md`

## `sources/bpf-next/arch/riscv/kernel/copy-unaligned.h`
- Purpose: declarations for scalar and optional vectorized unaligned copy helpers.
- Important symbols/config: vector helper prototypes gated by `CONFIG_RISCV_PROBE_VECTOR_UNALIGNED_ACCESS`.
- Dependencies: `size_t`, optional vector implementations elsewhere.
- Integration role: shared interface for callers selecting scalar or vector probe/copy paths.
- Risks: header advertises vector entry points conditionally; callers must follow the same config gating.
- Study notes: only prototypes, no inline policy.
