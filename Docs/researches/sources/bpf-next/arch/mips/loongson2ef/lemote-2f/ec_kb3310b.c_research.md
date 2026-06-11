# Research: sources/bpf-next/arch/mips/loongson2ef/lemote-2f/ec_kb3310b.c

Source group: `group-000792-f825c876a8c4`
Grouped report: `Docs/researches/groups/group-000792-f825c876a8c4_research.md`

## `sources/bpf-next/arch/mips/loongson2ef/lemote-2f/ec_kb3310b.c`
Purpose: low-level accessors for the KB3310B embedded controller used on netbooks/laptops. It exports indexed register reads/writes (`ec_read`, `ec_write`) protected by spinlocks, plus command/event helpers (`ec_query_seq`, `ec_query_event_num`, `ec_get_event_num`) using legacy I/O ports and delays. Risks: EC protocol timing is polling-based with hardcoded delays/timeouts, so failures surface as boot/runtime flakiness rather than structured errors.
