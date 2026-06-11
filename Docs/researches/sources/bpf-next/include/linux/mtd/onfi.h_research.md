# Research: sources/bpf-next/include/linux/mtd/onfi.h

Source group: `group-003789-84340f55f6a9`
Grouped report: `Docs/researches/groups/group-003789-84340f55f6a9_research.md`

## `sources/bpf-next/include/linux/mtd/onfi.h`
- Purpose: ONFI parameter-page and timing definitions for NAND.
- Key symbols: ONFI version/feature bits, timing-mode flags, packed `struct nand_onfi_params`, packed extended-param structs, reusable `struct onfi_params`.
- Dependencies/integration: raw NAND identification parses these structures and maps them into higher-level timing/config choices. Risk/study notes: little-endian packed wire-layout structs are ABI-critical; extended parameter pages are variable length, so consumers must use the length field rather than sizeof tricks.
