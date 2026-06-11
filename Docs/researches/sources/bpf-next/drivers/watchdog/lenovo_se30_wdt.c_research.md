# Research: sources/bpf-next/drivers/watchdog/lenovo_se30_wdt.c

Source group: `group-003514-f975d0ddfe88`
Grouped report: `Docs/researches/groups/group-003514-f975d0ddfe88_research.md`

## `sources/bpf-next/drivers/watchdog/lenovo_se30_wdt.c`
- Purpose/integration: DMI-gated Lenovo SE30 watchdog driver using an NCT6692 shared-memory window rather than simple I/O registers.
- Key symbols/dependencies: SHM transactions are encoded by `struct nct6692_reg` and `shm_get_ready()/read_shm_win()/write_shm_win()` against a mapped host-interface window; watchdog configuration uses module `0x10` and indexes `0x15/0x16`.
- Risks/study notes: Ping is a stop-feed-reenable sequence because hardware cannot refresh the active timer directly; SHM readiness is polled via changing transaction ID with bounded retries; as with SE10, platform creation is DMI-callback driven and singleton-like through a global `pdev`.
