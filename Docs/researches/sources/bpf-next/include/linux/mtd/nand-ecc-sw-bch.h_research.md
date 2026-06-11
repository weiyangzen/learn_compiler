# Research: sources/bpf-next/include/linux/mtd/nand-ecc-sw-bch.h

Source group: `group-003789-84340f55f6a9`
Grouped report: `Docs/researches/groups/group-003789-84340f55f6a9_research.md`

## `sources/bpf-next/include/linux/mtd/nand-ecc-sw-bch.h`
- Purpose: software BCH ECC engine interface for NAND.
- Key symbols: `struct nand_ecc_sw_bch_conf` with tweak context, BCH control, buffers, error locations, erased-page `eccmask`; init/calculate/correct/cleanup/get_engine APIs plus `-ENOTSUPP` stubs.
- Dependencies/integration: plugs into the generic `nand_ecc_engine` framework and reuses `struct nand_device` plus lib BCH. Risk/study notes: request tweaking/bounce-buffer handling is part of the engine’s private state, so IO path correctness depends on proper init/cleanup pairing.
