# Research: sources/bpf-next/include/linux/videodev2.h

Source group: `group-003822-29b0ceb23dad`
Grouped report: `Docs/researches/groups/group-003822-29b0ceb23dad_research.md`

## `sources/bpf-next/include/linux/videodev2.h`
Purpose: kernel wrapper around public V4L2 UAPI. Important symbols: includes `uapi/linux/videodev2.h` and `linux/time.h`/`linux/kernel.h`. Dependencies: V4L2 UAPI. Integration role: in-kernel users get the public video ABI plus a few common kernel types through one include. Risks: header is intentionally thin; real ABI lives in UAPI. Study notes: comment forbids kernel-specific conditionals in UAPI header and explains the split.
