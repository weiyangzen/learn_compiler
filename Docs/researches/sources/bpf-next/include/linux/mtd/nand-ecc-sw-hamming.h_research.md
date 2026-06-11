# Research: sources/bpf-next/include/linux/mtd/nand-ecc-sw-hamming.h

Source group: `group-003789-84340f55f6a9`
Grouped report: `Docs/researches/groups/group-003789-84340f55f6a9_research.md`

## `sources/bpf-next/include/linux/mtd/nand-ecc-sw-hamming.h`
- Purpose: software Hamming ECC engine interface for NAND.
- Key symbols: `struct nand_ecc_sw_hamming_conf`, public helpers for direct calculate/correct and engine-scoped variants, `sm_order` support for SmartMedia byte ordering, `-ENOTSUPP` stubs.
- Dependencies/integration: same engine framework as BCH but simpler ECC math. Risk/study notes: SmartMedia ordering is an explicit compatibility knob; callers must not mix raw/direct Hamming helpers with a mismatched layout assumption.
