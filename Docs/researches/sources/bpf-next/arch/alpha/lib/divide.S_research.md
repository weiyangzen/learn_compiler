# Research: sources/bpf-next/arch/alpha/lib/divide.S

Source group: `group-000680-1f2c354ef0ae`
Grouped report: `Docs/researches/groups/group-000680-1f2c354ef0ae_research.md`

## `sources/bpf-next/arch/alpha/lib/divide.S`
- Purpose: software integer division/remainder backend for Alpha, which lacks hardware divide.
- Important symbols/config: one source emits `__div*`/`__rem*`, signed/unsigned, 32/64-bit variants via `DIV` and `INTSIZE` defines; custom ABI uses `$24/$25` as inputs and `$27` as output; bit-at-a-time shift/subtract algorithm.
- Dependencies/integration/risk: compiler/runtime ABI-critical helper; division-by-zero falls through returning zeroed quotient/remainder state, so callers rely on compiler-generated semantics rather than explicit trapping here.
