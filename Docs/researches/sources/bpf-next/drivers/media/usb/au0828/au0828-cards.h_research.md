# Research: sources/bpf-next/drivers/media/usb/au0828/au0828-cards.h

Source group: `group-002243-a08e85a7d42a`
Grouped report: `Docs/researches/groups/group-002243-a08e85a7d42a_research.md`

## `sources/bpf-next/drivers/media/usb/au0828/au0828-cards.h`
- Purpose: numeric board identifiers for the AU0828 board table.
- Important symbols: `AU0828_BOARD_*` constants are used as `driver_info` values in the USB ID table and as switch keys across probe/setup paths.
- Dependencies/integration: shared by `au0828.h`, board setup, DVB attach, and tuner callback logic.
- Risks/study notes: numeric IDs must stay aligned with `au0828_boards[]`.
