# Research: sources/bpf-next/drivers/crypto/amlogic/Makefile

Source group: `group-001221-eb236b6163f5`
Grouped report: `Docs/researches/groups/group-001221-eb236b6163f5_research.md`

## `sources/bpf-next/drivers/crypto/amlogic/Makefile`
Purpose: build composition for the Amlogic GXL driver. Important configuration: `amlogic-gxl-crypto.o` is linked from `amlogic-gxl-core.o` and `amlogic-gxl-cipher.o` only, confirming there is no hash/RNG component in this subset. Study note: the object split is minimal compared with Allwinner and PPC4xx.
