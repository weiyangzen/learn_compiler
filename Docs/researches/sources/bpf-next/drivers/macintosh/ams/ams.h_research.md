# Research: sources/bpf-next/drivers/macintosh/ams/ams.h

Source group: `group-002068-3fe36ad6bad3`
Grouped report: `Docs/researches/groups/group-002068-3fe36ad6bad3_research.md`

## `sources/bpf-next/drivers/macintosh/ams/ams.h`
- Purpose: Internal interface shared by AMS core, input frontend, and PMU/I2C backends.
- Important symbols/config: `enum ams_irq`, singleton `struct ams`, extern `ams_info`, and backend/input attach function declarations.
- Dependencies/integration: centralizes callback contracts (`get_xyz`, `get_vendor`, `clear_irq`, `exit`) and shared state such as OF device, locks, and calibration.
- Risks/study notes: the lock discipline is documented only in comments; the singleton `ams_info` design forbids multi-device support by construction.
