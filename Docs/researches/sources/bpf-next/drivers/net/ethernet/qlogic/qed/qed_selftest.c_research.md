# Research: sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_selftest.c

Source group: `group-002621-a6b3fa77c09a`
Grouped report: `Docs/researches/groups/group-002621-a6b3fa77c09a_research.md`

## `sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_selftest.c`
- Purpose: implements driver self-tests for memory, interrupt, register, clock, and NVRAM integrity.
- Important symbols: `qed_selftest_memory()`, `qed_selftest_interrupt()`, `qed_selftest_register()`, `qed_selftest_clock()`, `qed_selftest_nvram()`.
- Dependencies: uses SP heartbeat ramrods, PTT acquisition, MCP BIST commands, MCP NVM image enumeration/attribute queries, raw NVM reads, and Linux `crc32`.
- Integration role: maintenance/diagnostic entry points for upper management tooling or ethtool-like self-test hooks.
- Risks: the memory and interrupt self-tests are both implemented as heartbeat ramrods in the visible code, so they verify responsiveness more than deep functional coverage. NVRAM CRC validation skips `NVM_TYPE_MDUMP` explicitly because crash-dump collection invalidates its CRC; any consumer expecting uniform CRC coverage should know that exception.
- Study notes: NVRAM validation converts the image body to big-endian word order before CRCing, matching firmware image format rather than host memory order. Buffer lifetime in the loop is carefully reset to avoid double-free on later failures.
