# Research: sources/bpf-next/drivers/power/supply/lp8727_charger.c

Source group: `group-003106-ff43d4f3235e`
Grouped report: `Docs/researches/groups/group-003106-ff43d4f3235e_research.md`

## `sources/bpf-next/drivers/power/supply/lp8727_charger.c`
- Purpose: charger-detection/charger-control driver for LP8727 USB switch + charger hardware, exposing separate AC/USB charger supplies plus a synthetic battery view.
- Important symbols/config: `lp8727_id_detection()` decodes accessory/charger type from interrupt status plus `STATUS1` charger-port bits and updates `devid`, USB switch routing, and chosen `chg_param`; `lp8727_charger_changed()` writes charger current/EOC settings into `LP8727_CHGCTRL2` based on the selected source profile.
- Dependencies/integration: I2C SMBus, optional platform data callbacks for battery presence/level/capacity/temp and per-source charging parameters, optional DT parsing of `debounce-ms` and child nodes with `charger-type`, and three registered supplies `"ac"`, `"usb"`, `"main_batt"`.
- Risks/study notes: several read paths ignore SMBus return codes; if platform data exists but callback pointers are NULL, battery properties can return success without initializing `val`; DT parsing assumes `charger-type` exists before calling `strcmp()`, which is brittle.
