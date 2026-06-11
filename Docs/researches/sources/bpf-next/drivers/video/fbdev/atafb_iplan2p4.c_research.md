# Research: sources/bpf-next/drivers/video/fbdev/atafb_iplan2p4.c

Source group: `group-003478-4cbebe414315`
Grouped report: `Docs/researches/groups/group-003478-4cbebe414315_research.md`

## `sources/bpf-next/drivers/video/fbdev/atafb_iplan2p4.c`
- Purpose: same rendering role as the 2-plane file, specialized for 4 interleaved planes (`BPL=4`).
- Key symbols: copy/fill/line routines mirror the 2-plane structure but duplicate mask/carry state per extra plane word.
- Dependencies/integration: same `atafb.h` contract and `atafb_utils.h` template-style inclusion pattern.
- Risks/study notes: logic is largely copy-scaled from 2-plane code, so maintenance risk is divergence or subtle off-by-one bugs across duplicated branches.
