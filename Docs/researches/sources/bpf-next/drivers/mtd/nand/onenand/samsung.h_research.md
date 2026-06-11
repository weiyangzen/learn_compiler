# Research: sources/bpf-next/drivers/mtd/nand/onenand/samsung.h

Source group: `group-002335-7cf115d4b8ac`
Grouped report: `Docs/researches/groups/group-002335-7cf115d4b8ac_research.md`

## `sources/bpf-next/drivers/mtd/nand/onenand/samsung.h`
- Hardware ABI header for the Samsung OneNAND controller block: register offsets, reset modes, interrupt/error bits, and the transfer-spare flag used by `onenand_samsung.c`.
- Important symbols: `*_OFFSET` register addresses, `ONENAND_MEM_RESET_*`, status bits like `LOCKED_BLK`, `LOAD_CMP`, `ERS_FAIL`, `LD_FAIL_ECC_ERR`, and `TSRF`.
- Risks/study notes: this file is pure register-contract surface, so correctness depends entirely on callers using the right controller-vs-device register space and interpreting bit meanings consistently.
