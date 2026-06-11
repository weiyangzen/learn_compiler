# Research: sources/bpftrace/tests/testprogs/usdt_test.c

Source group: `group-004701-116c874f99d4`
Grouped report: `Docs/researches/groups/group-004701-116c874f99d4_research.md`

## `sources/bpftrace/tests/testprogs/usdt_test.c`
Purpose: baseline looping USDT emitter with two providers and string payloads. Important symbols: volatile static strings `str1/2/3`, probes `tracetest:testprobe`, `tracetest:testprobe2`, `tracetest2:testprobe2`. Integration role: common runtime USDT target with reduced event frequency for stability.
