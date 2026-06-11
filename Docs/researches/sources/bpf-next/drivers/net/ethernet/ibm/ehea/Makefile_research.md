# Research: sources/bpf-next/drivers/net/ethernet/ibm/ehea/Makefile

Source group: `group-002473-c9ac1811228c`
Grouped report: `Docs/researches/groups/group-002473-c9ac1811228c_research.md`

## `sources/bpf-next/drivers/net/ethernet/ibm/ehea/Makefile`
Composite object definition for the eHEA driver.

- Purpose: builds `ehea.o` from `ehea_main.o`, `ehea_phyp.o`, `ehea_qmr.o`, and `ehea_ethtool.o`.
- Dependencies: enabled by `CONFIG_EHEA`.
- Integration role: shows the driver’s split: core netdev logic, hypervisor call layer, queue/MR management, and ethtool support.
- Risks: none visible.
- Study notes: absence of extra conditionals implies the entire eHEA stack is always built together once selected.
