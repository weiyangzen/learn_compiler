# Research: sources/bpf-next/drivers/crypto/allwinner/Makefile

Source group: `group-001220-c29cdceeed87`
Grouped report: `Docs/researches/groups/group-001220-c29cdceeed87_research.md`

## `sources/bpf-next/drivers/crypto/allwinner/Makefile`
- Purpose: Build router for Allwinner crypto subdirectories.
- Important symbols/config: `sun4i-ss/`, `sun8i-ce/`, `sun8i-ss/`.
- Dependencies: parent Allwinner Kconfig symbols.
- Integration role: isolates each hardware engine family into its own directory.
- Risks/study notes: none beyond showing that Sun4i SS and Sun8i CE are separate driver stacks.
