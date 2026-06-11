# Research: sources/bpf-next/drivers/watchdog/lenovo_se10_wdt.c

Source group: `group-003514-f975d0ddfe88`
Grouped report: `Docs/researches/groups/group-003514-f975d0ddfe88_research.md`

## `sources/bpf-next/drivers/watchdog/lenovo_se10_wdt.c`
- Purpose/integration: Lenovo SE10 watchdog driver created only on matching DMI systems; it talks to firmware/EC state via Super-I/O BRAM and command/data ports.
- Key symbols/dependencies: `set_bram()` writes `CUS_WDT_SWI/CFG`, `wdt_ping()` sends `CUS_WDT_FEED` over command port `0x6c/0x68`, and `get_chipID()` plus BRAM-base discovery use Super-I/O config port `0x2e`.
- Risks/study notes: `wdt_get_time()` returns `unsigned int` but uses `-EBUSY` on failure, which becomes a large positive value to callers; platform device creation is DMI-callback driven and global (`se10_pdev`); the code uses repeated `request_muxed_region()` for each port transaction, so contention handling is explicit but coarse.
