# Research: sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/psoc_global_conf_masks.h

Source group: `group-001010-e0392abb0b4a`
Grouped report: `Docs/researches/groups/group-001010-e0392abb0b4a_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/psoc_global_conf_masks.h`
- Auto-generated bitfield definitions for `PSOC_GLOBAL_CONF`, the broad PSOC-level configuration/reset/status block.
- Important areas: boot and firmware sequencing (`PCI_FW_FSM`, `BOOT_SEQ_*`, `SPI_IMG_STS`, `SPL_SOURCE`); scratch/semaphore/status registers; interrupt aggregation (`TIMEOUT_INTR`, `PERIPH_INTR`, combined interrupt bits); platform identity and strap sampling (`TARGETID`, `BOOT_STRAP_PINS`); reset topology (`PRSTN_RST_CFG`, `SW_ALL_RST_CFG`, `WD_RST_CFG`, `MNL_RST_CFG`, `UNIT_RST_N`); pad and bank configuration.
- Integration role: pairs with `psoc_global_conf_regs.h` and gives the field layout for system-level bring-up and reset orchestration. Risk is high because multiple reset config registers share the same bit layout but imply different reset sources, making accidental cross-use easy. Study notes: normalize the repeated reset-field groups first, then separately learn boot FSM bits and strap pins.
