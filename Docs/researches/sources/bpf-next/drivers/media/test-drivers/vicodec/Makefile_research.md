# Research: sources/bpf-next/drivers/media/test-drivers/vicodec/Makefile

Source group: `group-002234-dc628488f2dc`
Grouped report: `Docs/researches/groups/group-002234-dc628488f2dc_research.md`

## `sources/bpf-next/drivers/media/test-drivers/vicodec/Makefile`
- Purpose: links the vicodec module from codec core plus FWHT helpers.
- Key symbols: `vicodec-objs := vicodec-core.o codec-fwht.o codec-v4l2-fwht.o`.
- Integration/risk/study notes: clear split between transport/device layer (`vicodec-core`) and codec implementation/frontend (`codec-fwht*`).
