# Research: sources/bpf-next/drivers/media/pci/ivtv/ivtv-fileops.h

Source group: `group-002167-7a4fb4654f19`
Grouped report: `Docs/researches/groups/group-002167-7a4fb4654f19_research.md`

## `sources/bpf-next/drivers/media/pci/ivtv/ivtv-fileops.h`
Purpose: internal prototypes for V4L2 file operations and shared stream-claim helpers.

Important symbols/configuration:
- Declares open/read/write/close/poll functions plus capture/decode start/stop and mute helpers.
- Exposes `ivtv_claim_stream` / `ivtv_release_stream` for reuse by `ivtv-alsa` and other internal code.

Dependencies/integration:
- Included wherever stream lifecycle helpers are needed.

Risks:
- Minimal; the main coupling is that outside users of `ivtv_claim_stream` depend on its nuanced VBI side effects.

Study notes:
- This header marks which file-op helpers are treated as internal subsystem API rather than purely static implementation.
