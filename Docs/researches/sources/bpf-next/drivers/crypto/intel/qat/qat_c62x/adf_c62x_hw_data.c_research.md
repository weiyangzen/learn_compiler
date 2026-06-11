# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_c62x/adf_c62x_hw_data.c

Source group: `group-001240-41cdf75641ea`
Grouped report: `Docs/researches/groups/group-001240-41cdf75641ea_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_c62x/adf_c62x_hw_data.c`
c62x/gen2 hardware data population. Similar to c3xxx but scaled to 5 accelerators/10 AEs and a different SKU classifier (`8 -> SKU2`, `10 -> SKU4`). It reuses measured clock logic, fixed arbiter mappings, gen2 PFVF hooks, and standard gen2 device configuration. Dependencies are the same gen2 common layers plus heartbeat. Risk/study note: most behavior is inherited, so divergences are primarily topology/masks/SKU rules rather than algorithms.
