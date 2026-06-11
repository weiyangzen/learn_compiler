# Research: sources/bpf-next/drivers/bluetooth/bcm203x.c

Source group: `group-001071-e77b85f73b7f`
Grouped report: `Docs/researches/groups/group-001071-e77b85f73b7f_research.md`

## `sources/bpf-next/drivers/bluetooth/bcm203x.c`
- Purpose: Broadcom BCM2033 “Blutonium” USB firmware loader using a URB-driven staged download protocol.
- Important symbols/configuration: `struct bcm203x_data` holds driver state, firmware buffers, URB/work items, and a simple enum-like `state`; `bcm203x_complete` drives the protocol through `BCM203X_LOAD_MINIDRV` -> `SELECT_MEMORY` -> `CHECK_MEMORY` -> `LOAD_FIRMWARE` -> `CHECK_FIRMWARE` -> `RESET`; `bcm203x_probe` fetches `BCM2033-MD.hex` and `BCM2033-FW.bin`.
- Dependencies: USB URBs and workqueues, firmware loader, Bluetooth logging, atomics for shutdown, and fixed endpoints `0x81`/`0x02`.
- Integration role: like `ath3k.c`, this is a firmware staging driver rather than a full HCI transport; it boots the controller into a usable firmware state.
- Risks: the state machine lives in URB completion context and assumes specific single-byte acknowledgements (`'#'`, `'.'`); probe manually allocates resources with mixed devm/manual lifetime, so disconnect/shutdown ordering matters; no retry logic on firmware chunk failures.
- Study notes: treat it as an asynchronous downloader with workqueue-inserted timing gaps, not a normal data transport driver.
