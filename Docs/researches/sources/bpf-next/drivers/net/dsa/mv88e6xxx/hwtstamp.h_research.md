# Research: sources/bpf-next/drivers/net/dsa/mv88e6xxx/hwtstamp.h

Source group: `group-002371-8917afd17c1a`
Grouped report: `Docs/researches/groups/group-002371-8917afd17c1a_research.md`

## `sources/bpf-next/drivers/net/dsa/mv88e6xxx/hwtstamp.h`
- Purpose: register definitions and public API for mv88e6xxx PTP/hardware timestamp support.
- Important symbols: global and per-port PTP register macros, timestamp status bits, and the `#ifdef CONFIG_NET_DSA_MV88E6XXX_PTP` split between real declarations and `-EOPNOTSUPP`/no-op stubs.
- Integration: consumed by `hwtstamp.c` and by other driver code that conditionally exposes timestamping.
- Risks and study notes: the stubbed-out branch means callers can be unconditional at compile time; the status macros document only raw hardware fields, not higher-level policy.
