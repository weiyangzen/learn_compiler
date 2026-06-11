# Research: sources/bpf-next/drivers/mtd/nand/raw/nuvoton-ma35d1-nand-controller.c

Source group: `group-002342-118150e15904`
Grouped report: `Docs/researches/groups/group-002342-118150e15904_research.md`

## `sources/bpf-next/drivers/mtd/nand/raw/nuvoton-ma35d1-nand-controller.c`
- Purpose/integration: exec-op based NAND controller driver for Nuvoton MA35D1 with DMA-backed transfers and on-host BCH ECC correction in hardware.
- Important symbols/deps: `struct ma35_nand_info`/`struct ma35_nand_chip`, `ma35_nand_attach_chip()`, `ma35_nand_hwecc_init()`, `ma35_nfi_correct()`, `ma35_nfi_ecc_check()`, DMA helpers `ma35_nand_do_{read,write}()`, page/subpage ECC I/O overrides, and `ma35_nfc_exec_op()`. DT child nodes provide chip selects; OOB layout places ECC at the end and free bytes after the bad-block marker.
- Risks/study notes: only CS0 has explicit enable/ready-interrupt handling in `ma35_nand_target_enable()`, so multi-CS behavior is visibly asymmetric. Supported hardware ECC strengths are only 8/12/24; 16-bit bus mode is rejected; DMA timeout and ECC-failure recovery paths are present but tightly controller-specific.
