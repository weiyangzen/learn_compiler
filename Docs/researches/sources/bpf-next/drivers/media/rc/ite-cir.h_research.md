# Research: sources/bpf-next/drivers/media/rc/ite-cir.h

Source group: `group-002231-04eb94b51daf`
Grouped report: `Docs/researches/groups/group-002231-04eb94b51daf_research.md`

## `sources/bpf-next/drivers/media/rc/ite-cir.h`
- Purpose: shared ABI/header for the ITE CIR driver, defining device state, per-model ops, timing/carrier constants, FIFO sizes, and large register/bitfield maps for IT87/IT85/IT8708/IT8709 hardware.
- Important symbols: `struct ite_dev_params`, `struct ite_dev`, carrier limits (`ITE_LCF_*`, `ITE_HCF_*`), conversion macro `ITE_BITS_TO_US`, TX encoding constants (`ITE_TX_*`), and all register offsets/bit masks used by `ite-cir.c`.
- Dependencies/integration: consumed directly by `ite-cir.c`; its register definitions are the contract between generic RC-core logic and chip-specific low-level code.
- Risks/study notes: comments show some ambiguity from incomplete vendor docs and reverse engineering, especially for IT8708/IT8709; a field comment says “tx high carrier frequency” for `rx_high_carrier_freq`, which is documentation noise worth ignoring when reading logic.
