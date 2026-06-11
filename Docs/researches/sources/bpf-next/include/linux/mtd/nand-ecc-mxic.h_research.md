# Research: sources/bpf-next/include/linux/mtd/nand-ecc-mxic.h

Source group: `group-003789-84340f55f6a9`
Grouped report: `Docs/researches/groups/group-003789-84340f55f6a9_research.md`

## `sources/bpf-next/include/linux/mtd/nand-ecc-mxic.h`
- Purpose: optional interface for Macronix external pipelined ECC engine support.
- Key symbols: getters for engine/ops, `mxic_ecc_process_data_pipelined()`, and stubs returning `NULL`/`-EOPNOTSUPP` when config symbols are absent.
- Dependencies/integration: bridges SPI/platform devices to the generic `nand_ecc_engine` abstraction. Risk/study notes: callers must handle compile-time-disabled stubs cleanly; this header intentionally makes feature presence a runtime-checkable contract.
