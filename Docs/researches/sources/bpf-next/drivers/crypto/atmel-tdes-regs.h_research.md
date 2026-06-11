# Research: sources/bpf-next/drivers/crypto/atmel-tdes-regs.h

Source group: `group-001222-01f4ea1a0edb`
Grouped report: `Docs/researches/groups/group-001222-01f4ea1a0edb_research.md`

## `sources/bpf-next/drivers/crypto/atmel-tdes-regs.h`
- Purpose: register-definition header for the Atmel TDES/DES engine, covering control/mode/status registers, key/data/IV registers, PDC DMA offsets, and versioning.
- Important symbols/configuration: `TDES_MR_*` fields select DES vs TDES vs XTEA, key mode, transfer mode, opmode, and feedback segment size; `TDES_INT_*` status bits and `TDES_PTCR_*` DMA controls define interrupt and PDC behavior.
- Dependencies: none beyond preprocessor constants.
- Integration role: visible here as a hardware description header; no matching implementation file is included in this work item.
- Risks: as with the AES/SHA register headers, these raw bit macros are easy to misuse without helper wrappers.
- Study notes: the presence of XTEA mode and PDC registers indicates this block is more general than plain DES/3DES, but no implementation details are visible in the provided subset.
