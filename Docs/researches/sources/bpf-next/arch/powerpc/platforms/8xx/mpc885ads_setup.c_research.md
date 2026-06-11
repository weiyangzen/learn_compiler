# Research: sources/bpf-next/arch/powerpc/platforms/8xx/mpc885ads_setup.c

Source group: `group-000842-7e2d5300d8f4`
Grouped report: `Docs/researches/groups/group-000842-7e2d5300d8f4_research.md`

## `sources/bpf-next/arch/powerpc/platforms/8xx/mpc885ads_setup.c`
- Purpose/role: MPC885ADS board setup with CPM pin mux, PHY reset sequencing, serial/Ethernet multiplexing, and DT node detachment for overlapping SCC3/SMC1 register blocks.
- Key symbols/deps: `mpc885ads_pins[]`, `CONFIG_MPC8xx_SECOND_ETH_*`, `bcsr`/`bcsr5`, BCSR resets for MII1/MII2, `of_detach_node(np)` on either SCC3 serial or Ethernet node.
- Risks/study notes: important visible integration detail: hardware multiplexing is reflected back into the live device tree by detaching one conflicting node, so driver visibility depends on this setup path.
