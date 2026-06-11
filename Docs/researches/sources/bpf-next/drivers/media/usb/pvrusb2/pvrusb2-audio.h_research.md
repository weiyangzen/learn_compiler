# Research: sources/bpf-next/drivers/media/usb/pvrusb2/pvrusb2-audio.h

Source group: `group-002265-829c31fbadc4`
Grouped report: `Docs/researches/groups/group-002265-829c31fbadc4_research.md`

## `sources/bpf-next/drivers/media/usb/pvrusb2/pvrusb2-audio.h`
**Purpose:** Internal declaration for MSP3400 routing updates. **Key symbols/config:** `pvr2_msp3400_subdev_update()`. **Deps/integration:** includes `pvrusb2-hdw-internal.h` so higher-level pvrusb2 hardware code can call into the chip adapter. **Risks:** none in the header itself. **Study notes:** header is intentionally minimal; behavior is all in the `.c`.
