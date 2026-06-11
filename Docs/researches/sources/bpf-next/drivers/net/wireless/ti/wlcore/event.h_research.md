# Research: sources/bpf-next/drivers/net/wireless/ti/wlcore/event.h

Source group: `group-002916-c491d8aaa3aa`
Grouped report: `Docs/researches/groups/group-002916-c491d8aaa3aa_research.md`

## `sources/bpf-next/drivers/net/wireless/ti/wlcore/event.h`
- Purpose: declares event IDs, wait-event enums, fw logger mailbox layout, and public event helper prototypes.
- Important symbols: `RSSI_SNR_TRIGGER_*_EVENT_ID`, `EVENT_MBOX_ALL_EVENT_ID`, `enum wlcore_wait_event` for completion waits, `EVENT_ENTER_POWER_SAVE_*`, `NUM_OF_RSSI_SNR_TRIGGERS`, and packed `struct fw_logger_information`.
- Integration role: `cmd.c` uses the wait-event enum indirectly through `wl->ops->wait_for_event()`, while `event.c` implements most declared handlers.
- ABI relevance: `fw_logger_information` is part of a firmware-shared memory layout consumed directly by `wlcore_event_fw_logger()`.
- Risks/study notes: event bit enums here are only a subset; the actual mailbox decoder lives elsewhere, so this header is the stable public surface rather than the full decode map.
