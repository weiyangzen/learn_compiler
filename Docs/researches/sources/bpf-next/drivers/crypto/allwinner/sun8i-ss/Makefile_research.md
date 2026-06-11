# Research: sources/bpf-next/drivers/crypto/allwinner/sun8i-ss/Makefile

Source group: `group-001221-eb236b6163f5`
Grouped report: `Docs/researches/groups/group-001221-eb236b6163f5_research.md`

## `sources/bpf-next/drivers/crypto/allwinner/sun8i-ss/Makefile`
Purpose: build glue for the older Allwinner Security System (SS) driver. Important configuration: `sun8i-ss.o` always includes `sun8i-ss-core.o` and `sun8i-ss-cipher.o`, with `sun8i-ss-prng.o` and `sun8i-ss-hash.o` added only when the respective Kconfig symbols are enabled. Integration/study notes: this split mirrors the CE driver structure and makes it clear hash/PRNG are optional features layered on the same core object.
