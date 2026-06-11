# Research: sources/bpf-next/include/soc/mscc/ocelot_dev.h

Source group: `group-003847-81d80cbe9517`
Grouped report: `Docs/researches/groups/group-003847-81d80cbe9517_research.md`

## `sources/bpf-next/include/soc/mscc/ocelot_dev.h`
- Purpose: bitfield definitions for the DEV block and associated PCS/MAC control registers for Ocelot ports.
- Important symbols: `DEV_CLOCK_CFG_*`, `DEV_MAC_*`, `DEV_EEE_CFG_*`, `DEV_MM_*` for frame preemption/mac-merge, and `PCS1G_*` / `DEV_PCS_FX100_*` for SGMII/100FX PCS control and status.
- Dependencies: implicit dependency on `BIT()`/`GENMASK()` macros; no local includes.
- Integration role: used by port bring-up code to reset MAC/PCS/PHY logic, set duplex/speed/IFG/EEE/preemption parameters, and read sticky link/error status.
- Risks: hardware-facing constants mix several functional units in one header, so misaddressed register use is easy if the caller does not keep target block separation clear.
- Study notes: the file naturally splits into MAC datapath control, EEE/preemption, 1G PCS autoneg/link status, and 100FX PCS control.
