# Research: sources/bpf-next/drivers/watchdog/riowd.c

Source group: `group-003516-ec9de505fbe3`
Grouped report: `Docs/researches/groups/group-003516-ec9de505fbe3_research.md`

## `sources/bpf-next/drivers/watchdog/riowd.c`
- Purpose/integration: miscdevice driver for Sun RIO watchdog implemented through a NatSemi Super I/O indexed register pair mapped from OF resources.
- Key symbols/config: only active register is `WDTO_INDEX` at index `0x05`, storing timeout in minutes; `riowd_writereg()` serializes index/data writes with a spinlock; `WDIOC_SETTIMEOUT` converts seconds to rounded-up minutes.
- Risks/study notes: singleton global `riowd_device` means only one instance is supported; driver uses legacy `of_ioremap/of_iounmap`; write path returns `1` on any nonzero write count rather than `count`, reflecting older misc watchdog conventions.
