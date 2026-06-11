# Research: sources/bpf-next/drivers/media/usb/pvrusb2/pvrusb2-context.h

Source group: `group-002265-829c31fbadc4`
Grouped report: `Docs/researches/groups/group-002265-829c31fbadc4_research.md`

## `sources/bpf-next/drivers/media/usb/pvrusb2/pvrusb2-context.h`
**Purpose:** Shared context/channel abstractions for pvrusb2 frontends. **Key symbols/config:** `struct pvr2_context`, `struct pvr2_channel`, `struct pvr2_context_stream`, creation/destruction/channel-claim APIs. **Deps/integration:** used by V4L2, DVB, and lower-level stream wrappers. **Risks:** the header exposes ownership/lifetime relationships but not locking rules beyond the source. **Study notes:** the central idea is “one hardware context, multiple channels, claimable streams”.
