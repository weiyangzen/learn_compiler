# Research: sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/handles.h

Source group: `group-001729-1f38609ac630`
Grouped report: `Docs/researches/groups/group-001729-1f38609ac630_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/handles.h`
- Purpose: documents and defines nouveau’s hard-coded object handles for display-related NVIF objects.
- Important symbols: `NV50_DISP_HANDLE_SYNCBUF`, `NV50_DISP_HANDLE_VRAM`, `NV50_DISP_HANDLE_WNDW_CTX(kind)`, and `NV50_DISP_HANDLE_CRC_CTX(head, i)`. Integration role: used when constructing CTXDMAs and CRC notifier objects. Risk/study note: uniqueness, not numeric meaning, is the stated invariant.
