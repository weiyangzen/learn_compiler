# Research: sources/bpf-next/drivers/mmc/host/sdhci-uhs2.h

Source group: `group-002325-33f5fc7cc026`
Grouped report: `Docs/researches/groups/group-002325-33f5fc7cc026_research.md`

## `sources/bpf-next/drivers/mmc/host/sdhci-uhs2.h`
- Purpose: UHS-II register map, bit definitions, capability field masks, and public function prototypes shared by the UHS-II implementation and any integrating SDHCI host driver.
- Important symbols:
  - Register offsets for UHS-II-only blocks: `SDHCI_UHS2_BLOCK_SIZE`, `...CMD_PACKET`, `...TRANS_MODE`, `...CMD`, `...RESPONSE`, `...INT_STATUS`, `...SETTINGS_PTR`, `...CAPS_PTR`.
  - Bitfield definitions for transfer mode, command encoding, reset, timer control, error classification, PHY/link capability parsing, and configurable settings.
  - Exported API surface: `sdhci_uhs2_reset`, `sdhci_uhs2_set_power`, `sdhci_uhs2_set_timeout`, `sdhci_uhs2_add_host`, `sdhci_uhs2_remove_host`, `sdhci_uhs2_clear_set_irqs`, `sdhci_uhs2_irq`.
- Dependencies and integration:
  - Depends only on generic kernel bit macros here, but semantically defines the ABI between `sdhci-uhs2.c` and host/controller code.
  - Error masks (`SDHCI_UHS2_INT_*_MASK`) are used as policy boundaries in IRQ and reset handling.
- Risks and study notes:
  - This header is effectively hardware ABI; wrong masks/shifts would silently corrupt link setup or capability parsing.
  - `SDHCI_UHS2_TRAN_1_N_DAT_GAP_MASK` vs `...N_DATA_GAP_MASK` naming is easy to misread; study callsites carefully.
  - Good entrypoints for understanding semantics are the command/transfer-mode fields and capability masks, since they directly map to `sdhci-uhs2.c`.
