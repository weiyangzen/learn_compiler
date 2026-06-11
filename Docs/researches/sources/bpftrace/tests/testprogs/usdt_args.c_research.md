# Research: sources/bpftrace/tests/testprogs/usdt_args.c

Source group: `group-004701-116c874f99d4`
Grouped report: `Docs/researches/groups/group-004701-116c874f99d4_research.md`

## `sources/bpftrace/tests/testprogs/usdt_args.c`
Purpose: exhaustive USDT argument-location fixture. Important symbols: `all_types_t`, `PROBE_REG`, `PROBE_ADDRESS`, `PROBE_INDEX` macros, compiler-conditional register forcing, and many `USDT(usdt_args, ...)` probes for constants/registers/stack/indexed memory. Integration role: validates argument decoding across width/sign/location combinations. Risks/study notes: highly compiler- and optimization-sensitive by design; comments explicitly note GCC/Clang differences.
