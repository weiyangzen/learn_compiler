# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/ppatomfwctrl.h

Source group: `group-001584-43cbccac5f94`
Grouped report: `Docs/researches/groups/group-001584-43cbccac5f94_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/ppatomfwctrl.h`
- Purpose: declares the newer firmware-control API and the decoded data carriers it fills.
- Important symbols/configuration: master-table index macros, `pp_atomfwctrl_voltage_table`, `pp_atomfwctrl_clock_dividers_soc15`, `pp_atomfwctrl_avfs_parameters`, GPIO/boot/SMC-DPM parameter structs, and the exported query functions.
- Dependencies/integration: includes `hwmgr.h`; acts as the public interface for SoC15-era BIOS/firmware parsing code in `ppatomfwctrl.c`.
- Risks/study notes: several struct fields are direct copies of firmware table layout, not normalized driver-level abstractions; consumers need to know units and revision assumptions from the implementation, because the header itself provides little semantic guidance.
