# Research: sources/bpf-next/net/mctp/Makefile

Source group: `group-004099-9c205cb5e094`
Grouped report: `Docs/researches/groups/group-004099-9c205cb5e094_research.md`

## `sources/bpf-next/net/mctp/Makefile`
- Purpose: object composition for MCTP core and tests.
- Important symbols: `mctp-objs := af_mctp.o device.o route.o neigh.o`; `obj-$(CONFIG_MCTP_TEST) += test/utils.o`.
- Dependencies: `CONFIG_MCTP`, `CONFIG_MCTP_TEST`.
- Integration role: indicates the core is a single linked `mctp.o`, while KUnit test sources are included from `af_mctp.c`/`route.c` and share common helpers from `test/utils.o`.
- Risks: tests are partly included via C inclusion rather than separate objects, so static internals remain testable but coupling is high.
- Study notes: `device.o`, `route.o`, `neigh.o`, `af_mctp.o` form the visible runtime core.
