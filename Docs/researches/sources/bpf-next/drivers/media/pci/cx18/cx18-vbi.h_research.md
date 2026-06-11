# Research: sources/bpf-next/drivers/media/pci/cx18/cx18-vbi.h

Source group: `group-002159-5a9141f4f708`
Grouped report: `Docs/researches/groups/group-002159-5a9141f4f708_research.md`

## `sources/bpf-next/drivers/media/pci/cx18/cx18-vbi.h`
- Purpose: publishes the VBI processing entry point and a line-usage helper declaration.
- Important symbols: `cx18_process_vbi_data()` and `cx18_used_line()`.
- Dependencies: relies on cx18 core/VBI state types.
- Integration role: small API boundary between stream completion handling and VBI-specific payload rewriting.
- Risks: `cx18_used_line()` is declared but not shown here, so consumers depend on functionality outside this subset.
- Study notes: the visible implementation only processes VBI when `streamtype == CX18_ENC_STREAM_TYPE_VBI`.
