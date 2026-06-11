# Research: sources/bpf-next/arch/arm/lib/div64.S

Source group: `group-000696-1236501a94fe`
Grouped report: `Docs/researches/groups/group-000696-1236501a94fe_research.md`

## `sources/bpf-next/arch/arm/lib/div64.S`
Implements nonstandard helper `__do_div64` for 64-bit dividend / 32-bit divisor, returning quotient in `yh:yl` and remainder in `xh`. It optimizes easy cases (0/1, powers of two), handles upper and lower quotient halves separately, and calls `__div0` on divide-by-zero. Integration role is `do_div()` backend; study the unusual calling convention because it is ABI-internal, not C-call compatible.
