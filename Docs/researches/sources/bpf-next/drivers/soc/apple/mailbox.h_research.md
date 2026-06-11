# Research: sources/bpf-next/drivers/soc/apple/mailbox.h

Source group: `group-003285-2febf5924e39`
Grouped report: `Docs/researches/groups/group-003285-2febf5924e39_research.md`

## `sources/bpf-next/drivers/soc/apple/mailbox.h`
- Purpose: internal/public interface for the Apple mailbox driver.
- Important symbols: `struct apple_mbox_msg` (96-bit wire message), `struct apple_mbox` state object with RX/TX locks, completion, callback hook, and exported function prototypes.
- Dependencies/config: device/IO types and the hidden `struct apple_mbox_hw` defined privately in `mailbox.c`.
- Integration role: consumer-facing contract used by RTKit and other Apple SoC clients.
- Risks/study notes: callbacks are stored directly in the shared `struct apple_mbox`, so a mailbox instance is effectively single-consumer in this design.
