# Research: sources/bpf-next/drivers/mtd/nand/raw/sunxi_nand.c

Source group: `group-002344-f741213cd329`
Grouped report: `Docs/researches/groups/group-002344-f741213cd329_research.md`

## `sources/bpf-next/drivers/mtd/nand/raw/sunxi_nand.c`
Feature-rich Allwinner NAND controller driver with exec-op support, timing negotiation, HW ECC, randomizer support, variable protected OOB/user-data handling, and optional DMA/MDMA.

- Architecture is split between controller capabilities (`struct sunxi_nfc_caps`), controller runtime (`struct sunxi_nfc`), and per-chip state (`struct sunxi_nand_chip`); SoC differences are table-driven through `sunxi_nfc_*_caps`.
- ECC path is the core of the file: `sunxi_nand_hw_ecc_ctrl_init` derives step size/strength/bytes, optionally maximizes strength, allocates per-step user-data sizing, installs custom OOB layout, and chooses DMA or PIO page/subpage callbacks.
- The controller-specific protected OOB model is unusual: each ECC step has user-data bytes preceding ECC bytes, accessed through `USER_DATA` registers and optionally `USER_DATA_LEN`; helpers like `sunxi_get_oob_offset`, `sunxi_nfc_hw_ecc_get_prot_oob_bytes`, and `sunxi_nfc_hw_ecc_set_prot_oob_bytes` define the effective ABI.
- Scrambling/randomizer support is first-class: fixed seed tables, per-page/per-ECC-step seed derivation, BBM de-randomization/re-randomization, and wrapped read/write helpers ensure erased-page heuristics work despite scrambling.
- Main risks: very large state space across SoCs, ECC sizes, randomizer, DMA/PIO, and variable OOB layouts; erased-page fallback logic is subtle; and callers relying on generic OOB assumptions can easily be wrong here.
