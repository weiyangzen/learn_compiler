# Research: sources/bpf-next/arch/arm64/kvm/hyp/nvhe/clock.c

Source group: `group-000736-c545959091e0`
Grouped report: `Docs/researches/groups/group-000736-c545959091e0_research.md`

## `sources/bpf-next/arch/arm64/kvm/hyp/nvhe/clock.c`
- Purpose: double-buffered tracing clock conversion from counter cycles to nanoseconds for EL2 tracing.
- Important symbols/config:
  `trace_clock_data`, `trace_clock_update()`, `trace_clock()`, `__clock_mult_uint128()`.
- Dependencies/integration:
  uses arch timer counter and host-supplied mult/shift/epoch values; paired with `nvhe/clock.h`.
- Risks:
  comment explicitly says readers are not fully excluded from modified bank during update, so correctness relies on bank flip with release/acquire and whole-bank writes before publish.
  host data is untrusted by comment; consumers must treat it as timing only.
- Study notes:
  overflow handling switches from 64-bit multiply to `__uint128_t` once cycle delta crosses a precomputed threshold.
