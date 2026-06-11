# Research: sources/bpf-next/drivers/media/test-drivers/Makefile

Source group: `group-002234-dc628488f2dc`
Grouped report: `Docs/researches/groups/group-002234-dc628488f2dc_research.md`

## `sources/bpf-next/drivers/media/test-drivers/Makefile`
- Purpose: build manifest for media test-driver objects/directories.
- Key symbols: `obj-$(CONFIG_...)` entries for `vidtv/`, `vicodec/`, `vim2m.o`, `vimc/`, `vivid/`, `visl/`.
- Integration/risk/study notes: alphabetical ordering is explicitly required; this file is the bridge from Kconfig symbols to actual object inclusion.
