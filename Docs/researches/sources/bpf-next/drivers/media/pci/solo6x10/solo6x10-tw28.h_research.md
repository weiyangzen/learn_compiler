# Research: sources/bpf-next/drivers/media/pci/solo6x10/solo6x10-tw28.h

Source group: `group-002175-9199877a5cba`
Grouped report: `Docs/researches/groups/group-002175-9199877a5cba_research.md`

## `sources/bpf-next/drivers/media/pci/solo6x10/solo6x10-tw28.h`
- Purpose: Techwell register-address macros and public interface for the `tw28` helper layer.
- Important symbols/config:
  - `TW_CHIP_OFFSET_ADDR(n)` maps chip index to I2C address.
  - Separate address macros exist for TW2815 and TW286x families, especially for AV status and audio gain/volume.
  - Declares initialization, V4L2 control, audio gain, and video-status helpers.
- Dependencies/integration:
  - Included by ALSA and V4L2 code plus `solo6x10-tw28.c`.
- Risks:
  - Callers must choose the correct macro family; the runtime abstraction sits in `tw28.c`, not here.
- Study notes:
  - This header is the narrow public contract for the otherwise table-heavy Techwell support.
