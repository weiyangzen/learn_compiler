# Research: sources/bpf-next/drivers/pinctrl/sophgo/Makefile

Source group: `group-003057-a1671439f6aa`
Grouped report: `Docs/researches/groups/group-003057-a1671439f6aa_research.md`

## `sources/bpf-next/drivers/pinctrl/sophgo/Makefile`
- Purpose: build composition for the Sophgo pinctrl subtree.
- Important symbols: `pinctrl-sophgo.o` is the shared library object and is assembled from `pinctrl-sophgo-common.o` plus optional family ops (`pinctrl-cv18xx.o`, `pinctrl-sg2042-ops.o`) under config control.
- SoC modules: standalone objects `pinctrl-cv1800b.o`, `pinctrl-cv1812h.o`, `pinctrl-sg2000.o`, `pinctrl-sg2002.o`, `pinctrl-sg2042.o`, and `pinctrl-sg2044.o` are built only when their corresponding Kconfig symbol is enabled.
- Integration role: concrete SoC drivers rely on symbols exported by the shared `pinctrl-sophgo.o`, so Kconfig’s `select PINCTRL_SOPHGO_COMMON` is required for correct linkage.
- Risks and study notes: family ops are linked into the common object rather than directly into each SoC object, so missing `select` relationships would manifest as unresolved-symbol or missing-behavior issues rather than obvious compile errors in the SoC file itself.
