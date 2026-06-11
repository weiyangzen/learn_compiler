# Research: sources/bpf-next/drivers/mfd/rsmu.h

Source group: `group-002294-219981960cd5`
Grouped report: `Docs/researches/groups/group-002294-219981960cd5_research.md`

## `sources/bpf-next/drivers/mfd/rsmu.h`
- Purpose: Private MFD header for Renesas SMU drivers.
- Important symbols/config:
  - `RSMU_CM_SCSR_BASE` defines the register-space boundary used by page-selection logic in bus drivers.
  - Declares `rsmu_core_init()` / `rsmu_core_exit()`.
- Dependencies/integration:
  - Includes public `linux/mfd/rsmu.h` for shared device data definitions.
- Risks:
  - Very small file; semantics depend entirely on external `struct rsmu_ddata`.
- Study notes: This header exists mainly to share the CM page-base constant across I2C and SPI transports.
