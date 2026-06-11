# Research: sources/bpf-next/drivers/mtd/nand/raw/ingenic/ingenic_nand_drv.c

Source group: `group-002339-715de8a425ee`
Grouped report: `Docs/researches/groups/group-002339-715de8a425ee_research.md`

## `sources/bpf-next/drivers/mtd/nand/raw/ingenic/ingenic_nand_drv.c`
- Purpose: main Ingenic JZ47xx NAND controller driver, using NEMC address windows plus optional external ECC hardware.
- Important symbols: `struct jz_soc_info` encodes per-SoC command/address/data offsets and OOB-layout quirks; `struct ingenic_nfc` owns the controller and bank list; `struct ingenic_nand` stores per-chip GPIOs and read/write direction for ECC callbacks. `ingenic_nand_exec_op()` implements the modern `exec_op` interface by asserting a NEMC bank and replaying NAND op instructions.
- ECC/configuration: `ingenic_nand_attach_chip()` computes `chip->ecc.bytes`, binds either host ECC hooks or software ECC, moves BBT markers out of OOB if needed, and installs custom OOB layouts for `qi,lb60` or JZ4725B.
- Dependencies: depends on `linux/jz4780-nemc.h`, child DT nodes per NAND chip, optional `rb` and `wp` GPIOs, and optionally an ECC engine resolved once by `of_ingenic_ecc_get()`.
- Integration role: this is the NAND-facing half of the Ingenic stack; it delegates ECC math to `ingenic_ecc_*()` and low-level bus assertions to the NEMC subsystem.
- Risks: every chip is initialized from child nodes, but GPIO lookup uses the parent `dev`, not the child node directly; multiple child chips could make GPIO/resource binding subtle. The driver defaults `chip->ecc.engine_type = NAND_ECC_ENGINE_TYPE_ON_HOST`, so deferred or missing ECC hardware is a hard dependency unless the core/device tree overrides behavior.
- Study notes: the clean separation is “NEMC bus access here, BCH/RS details elsewhere”; compare OOB-layout handling with the SoC-specific ECC drivers.
