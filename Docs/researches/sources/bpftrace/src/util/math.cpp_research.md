# Research: sources/bpftrace/src/util/math.cpp

Source group: `group-004698-56a876a28d2b`
Grouped report: `Docs/researches/groups/group-004698-56a876a28d2b_research.md`

## `sources/bpftrace/src/util/math.cpp`
Implements `round_up_to_next_power_of_two()` using the standard bit-hack. Integration role: CPU-mask and sizing calculations that need cheap power-of-two ceilings. Risk: intentionally limited to 32-bit inputs up to `2^31`.
