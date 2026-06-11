# Research: sources/bpf-next/drivers/mtd/nand/raw/atmel/pmecc.h

Source group: `group-002336-5e09ee3015fa`
Grouped report: `Docs/researches/groups/group-002336-5e09ee3015fa_research.md`

## `sources/bpf-next/drivers/mtd/nand/raw/atmel/pmecc.h`
- Purpose: public interface between Atmel NAND controller code and the PMECC engine implementation.
- Important symbols: `struct atmel_pmecc_user_req` captures requested page/OOB/ECC geometry; constants `ATMEL_PMECC_MAXIMIZE_ECC_STRENGTH`, `ATMEL_PMECC_SECTOR_SIZE_AUTO`, and `ATMEL_PMECC_OOBOFFSET_AUTO` signal auto-selection behavior.
- Exported API: acquisition (`devm_atmel_pmecc_get()`), per-chip session creation (`atmel_pmecc_create_user()`), engine lifecycle (`reset`, `enable`, `disable`, `wait_rdy`), and data-plane hooks for correction and ECC-byte extraction.
- Dependencies/integration: included by `nand-controller.c`; assumes Linux `struct device` and opaque `struct atmel_pmecc`/`struct atmel_pmecc_user` definitions from the C file.
- Risks/study notes: header exposes only opaque handles, so all geometry derivation happens in the C implementation; consumers must respect the enable/wait/disable protocol.
