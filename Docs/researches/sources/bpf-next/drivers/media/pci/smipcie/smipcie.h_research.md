# Research: sources/bpf-next/drivers/media/pci/smipcie/smipcie.h

Source group: `group-002174-f626a3d9b827`
Grouped report: `Docs/researches/groups/group-002174-f626a3d9b827_research.md`

## `sources/bpf-next/drivers/media/pci/smipcie/smipcie.h`
- Purpose: register map, device topology structs, and helper macros for the SMI PCIe driver.
- Important symbols/configuration:
  - Large MMIO register base/offset map for MSI, system control, IR, I2C, DTV, and DMA blocks.
  - Interrupt bit definitions like `DMA_A_CHAN0_DONE_INT`, `IR_X_INT`, `ALL_INT`.
  - DMA sizing constant `SMI_TS_DMA_BUF_SIZE = 1024 * 188`.
  - Device-model structs: `smi_cfg_info`, `smi_rc`, `smi_port`, `smi_dev`.
  - MMIO macros `smi_read`, `smi_write`, `smi_andor`, `smi_set`, `smi_clear` all assume a local `dev` variable.
- Dependencies:
  - Linux PCI/I2C/DMA/workqueue/media headers.
- Integration role:
  - Shared ABI/state header for `smipcie-main.c` and `smipcie-ir.c`.
- Risks:
  - Macro style shares the same “local variable must be named `dev`” fragility as the SAA7164 header.
  - Several struct fields are mutable pointers to config strings (`char *name`, `char *rc_map`) even though all visible instances are static constants.
- Study notes:
  - Use this file to decode the register-level intent of `smipcie-main.c`; it is the hardware contract.
