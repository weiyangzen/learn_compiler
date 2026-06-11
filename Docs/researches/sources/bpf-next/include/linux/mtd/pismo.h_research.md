# Research: sources/bpf-next/include/linux/mtd/pismo.h

Source group: `group-003789-84340f55f6a9`
Grouped report: `Docs/researches/groups/group-003789-84340f55f6a9_research.md`

## `sources/bpf-next/include/linux/mtd/pismo.h`
- Purpose: small platform-data definition for PISMO memory hardware.
- Key symbols: `struct pismo_pdata` with `set_vpp` callback, opaque `vpp_data`, and up to five chip-select physical addresses.
- Dependencies/integration: likely consumed by a PISMO map driver to expose multiple flash windows. Risk/study notes: very thin board contract; `cs_addrs` layout is the only visible hardware topology here.
