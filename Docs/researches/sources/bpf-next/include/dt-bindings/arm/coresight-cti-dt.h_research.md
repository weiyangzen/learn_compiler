# Research: sources/bpf-next/include/dt-bindings/arm/coresight-cti-dt.h

Source group: `group-003720-1c67030d286f`
Grouped report: `Docs/researches/groups/group-003720-1c67030d286f_research.md`

## `sources/bpf-next/include/dt-bindings/arm/coresight-cti-dt.h`
Pure DT-binding ABI header enumerating CoreSight CTI trigger signal IDs (`GEN_IO` through `ELA_DBGREQ`, capped by `CTI_TRIG_MAX`). It has no code dependencies beyond the preprocessor and integrates as the numeric contract between device tree data and CTI drivers; the risk is ABI stability, since renumbering breaks existing DTS files.
