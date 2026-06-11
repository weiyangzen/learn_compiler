# Research: sources/bpf-next/sound/soc/sdca/Makefile

Source group: `group-004383-4db0184d1be9`
Grouped report: `Docs/researches/groups/group-004383-4db0184d1be9_research.md`

## `sources/bpf-next/sound/soc/sdca/Makefile`
- Purpose: Build manifest for SDCA core, class driver, and class-function driver.
- Key symbols/config: `snd-soc-sdca-y` always includes parsing, device registration, regmap, ASoC, and UMP pieces; `sdca_hid.o`, `sdca_interrupts.o`/`sdca_jack.o`, and `sdca_fdl.o` are gated by the optional Kconfig booleans.
- Dependencies/integration: `snd-soc-sdca.o` is the shared library used by the class drivers; `snd-soc-sdca-class.o` and `snd-soc-sdca-class-function.o` build separately on top.
- Risks/study notes: feature partitioning matches symbol namespaces in the C files, so unresolved symbol issues would usually trace back to these config-conditioned object lists.
