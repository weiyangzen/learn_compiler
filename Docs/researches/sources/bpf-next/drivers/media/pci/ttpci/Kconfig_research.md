# Research: sources/bpf-next/drivers/media/pci/ttpci/Kconfig

Source group: `group-002175-9199877a5cba`
Grouped report: `Docs/researches/groups/group-002175-9199877a5cba_research.md`

## `sources/bpf-next/drivers/media/pci/ttpci/Kconfig`
- Purpose: build-time menu for SAA7146-based “budget” DVB drivers.
- Important symbols/config:
  - `DVB_BUDGET_CORE` selects `VIDEO_SAA7146` and `TTPCI_EEPROM`.
  - `DVB_BUDGET`, `DVB_BUDGET_CI`, and `DVB_BUDGET_AV` are separate tristate drivers layered on the core.
  - Each option `select`s many frontend/tuner subdrivers when `MEDIA_SUBDRV_AUTOSELECT` is enabled.
  - `DVB_BUDGET_CI` depends on `RC_CORE`; `DVB_BUDGET_AV` depends on `VIDEO_DEV`.
- Dependencies/integration:
  - Determines which of `budget-core`, `budget`, `budget-ci`, and `budget-av` are built.
- Risks:
  - Heavy `select` usage makes frontend dependencies implicit rather than local to the `.c` files.
- Study notes:
  - This is the feature boundary between plain DVB cards, CI-capable cards, and analog-input cards.
