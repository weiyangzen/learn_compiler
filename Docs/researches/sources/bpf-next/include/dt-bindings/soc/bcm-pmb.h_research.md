# Research: sources/bpf-next/include/dt-bindings/soc/bcm-pmb.h

Source group: `group-003739-be2b1a7b9462`
Grouped report: `Docs/researches/groups/group-003739-be2b1a7b9462_research.md`

## `sources/bpf-next/include/dt-bindings/soc/bcm-pmb.h`
Broadcom PMB block identifiers for a small set of units (`PCIE*`, `HOST_USB`, `SATA`). Purpose is SoC binding-level identification of PMB-managed blocks, probably for power/clock management code. Risk is low; the main study point is that these are block IDs, not reset or power-domain indices in the generic framework sense.
