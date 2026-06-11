# Research: sources/bpf-next/drivers/hid/intel-ish-hid/ishtp/init.c

Source group: `group-001870-3b285e40d144`
Grouped report: `Docs/researches/groups/group-001870-3b285e40d144_research.md`

## `sources/bpf-next/drivers/hid/intel-ish-hid/ishtp/init.c`
Purpose: initializes `struct ishtp_device` runtime state and starts link-layer bring-up. Important symbols: `ishtp_device_init()` sets locks, waitqueues, lists, FIFO state, host-client bitmap reservation, HBM work item, and devm-managed firmware loader work; `ishtp_start()` waits for HBM start then sends `QUERY_SUBSCRIBERS`.

Dependencies/integration: minimal bootstrap layer atop `hbm.c`, `loader.c`, and `ishtp-dev.h`. Risks/study notes: initialization order matters because later IRQ/workqueue code assumes lists and waitqueues are live; reserving host client ID 0 is the visible convention tying back to HBM control traffic.
