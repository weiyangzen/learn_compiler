# Research: sources/bpf-next/drivers/staging/octeon/ethernet-rgmii.c

Source group: `group-003342-c9f9c30c70ee`
Grouped report: `Docs/researches/groups/group-003342-c9f9c30c70ee_research.md`

## `sources/bpf-next/drivers/staging/octeon/ethernet-rgmii.c`
- Purpose: RGMII/GMII-specific open path and preamble-error workaround logic.
- Key symbols: `cvm_oct_set_hw_preamble()`, `cvm_oct_check_preamble_errors()`, `cvm_oct_rgmii_poll()`, `cvm_oct_rgmii_open()`, `global_register_lock`.
- Dependencies/integration: called from the RGMII netdev ops in `ethernet.c`; interacts with GMX/IPD CSRs and common link-poll/open helpers.
- Risks: 10 Mbps preamble handling is hardware-quirk driven and mutates global/shared registers under a global lock; wrong assumptions here could affect multiple ports.
- Study notes: in PHY mode it still keeps a polling hook solely for preamble diagnostics, even though link state mostly comes from phylib.
