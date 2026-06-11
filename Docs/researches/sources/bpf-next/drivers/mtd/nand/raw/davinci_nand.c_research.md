# Research: sources/bpf-next/drivers/mtd/nand/raw/davinci_nand.c

Source group: `group-002337-7db5e85b7de6`
Grouped report: `Docs/researches/groups/group-002337-7db5e85b7de6_research.md`

## `sources/bpf-next/drivers/mtd/nand/raw/davinci_nand.c`
- Purpose: DaVinci/Keystone platform NAND driver for TI AEMIF-connected NAND, supporting generic NAND ops plus either 1-bit Hamming ECC or controller-specific 4-bit BCH-like syndrome correction.
- Important symbols/config:
  - `struct davinci_nand_pdata` carries masks, chipselect wiring, partition defaults, ECC mode/bits, and BBT overrides.
  - `struct davinci_nand_info` stores controller/chip state, mapped command window, AEMIF timing base, current chipselect, and clock.
  - ECC paths split between `nand_davinci_*_1bit()` and `nand_davinci_*_4bit()` families.
  - OOB layouts are specialized for 4-bit ECC on small and large page devices.
- Dependencies/integration:
  - Uses platform/OF properties, TI AEMIF timing API, raw NAND generic ops, MTD partition registration, and global serialization for 4-bit ECC hardware (`ecc4_busy`).
  - `davinci_nand_setup_interface()` translates NAND SDR timing requirements into AEMIF chipselect timing registers.
  - Probe wires `nand_controller_ops` with `attach_chip`, `exec_op`, and `setup_interface`, then calls `nand_scan()`.
- Risks:
  - The 4-bit ECC path is globally serialized across the whole AEMIF domain; only one such user can exist at a time.
  - `ecc4_busy` is set based on `ecc_bits == 4`, but removal clears it based on `chip->ecc.placement == NAND_ECC_PLACEMENT_INTERLEAVED`; that asymmetry is worth verifying.
  - 4-bit correction code depends on hardware syndrome/address calculation sequencing and busy polling, so suspend/resume and error-state handling are sensitive.
- Study notes: separate three concerns when reading this file: OF/platform-data parsing, AEMIF timing setup, and ECC mode selection. The 4-bit path intentionally avoids the normal interleaved OOB model in some cases because of BBM/OOB update constraints.
