# Research: sources/bpf-next/drivers/mtd/nand/raw/stm32_fmc2_nand.c

Source group: `group-002344-f741213cd329`
Grouped report: `Docs/researches/groups/group-002344-f741213cd329_research.md`

## `sources/bpf-next/drivers/mtd/nand/raw/stm32_fmc2_nand.c`
Large STM32 FMC2 NAND controller driver supporting exec-op, SDR timing setup, Hamming/BCH ECC, sequencer mode, DMA, IRQ-driven completion, and multiple chip selects.

- The driver models controller-wide state in `struct stm32_fmc2_nfc` and per-chip wiring/timings in `struct stm32_fmc2_nand`; register programming is heavily abstracted via `regmap` and many `FMC2_*` bitfield macros.
- ECC handling is central: `stm32_fmc2_nfc_attach_chip` requires `NAND_ECC_ENGINE_TYPE_ON_HOST`, chooses a valid configuration from `stm32_fmc2_nfc_ecc_caps`, sets OOB layout after reserving a 2-byte BBM, and selects either polling callbacks or sequencer+DMA callbacks.
- Fast-path page I/O uses the FMC2 sequencer plus three DMA streams (`tx`, `rx`, `ecc`): `stm32_fmc2_nfc_rw_page_init`, `stm32_fmc2_nfc_xfer`, `stm32_fmc2_nfc_seq_read_page`, `stm32_fmc2_nfc_seq_write_page`, with IRQ state tracking split between sequencer and BCH events.
- DT parsing is strict: exactly one NAND child, explicit `reg` CS assignments, optional per-chip WP GPIO, and SoC-specific limits via `stm32_fmc2_nfc_data` (`max_ncs`, optional `set_cdev` logic for MP1 vs MP25 topologies).
- Main risks: high complexity across DMA/IRQ/ECC/timing paths, several fallback paths with partial resource setup, sequencing depends on exact ECC byte offsets in OOB, and suspend/resume must reconstruct controller state and reset chips correctly.
