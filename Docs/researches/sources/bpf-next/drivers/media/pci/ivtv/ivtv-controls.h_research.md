# Research: sources/bpf-next/drivers/media/pci/ivtv/ivtv-controls.h

Source group: `group-002167-7a4fb4654f19`
Grouped report: `Docs/researches/groups/group-002167-7a4fb4654f19_research.md`

## `sources/bpf-next/drivers/media/pci/ivtv/ivtv-controls.h`
Purpose: small interface header for ivtv control ops and decoder timing query.

Important symbols/configuration:
- Declares `ivtv_cxhdl_ops`, `ivtv_hdl_out_ops`, and `ivtv_g_pts_frame`.

Dependencies/integration:
- Consumed by probe/init code and any file that needs decoder PTS/frame reads.

Risks:
- Minimal; correctness depends entirely on the `.c` implementation.

Study notes:
- Useful as the narrow public surface for the control subsystem inside ivtv.
