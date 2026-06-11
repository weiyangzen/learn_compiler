# Research: sources/bpf-next/include/linux/mfd/upboard-fpga.h

Source group: `group-003781-a9985030d8a6`
Grouped report: `Docs/researches/groups/group-003781-a9985030d8a6_research.md`

## `sources/bpf-next/include/linux/mfd/upboard-fpga.h`
- Purpose: shared state/register definitions for the UP Board CPLD/FPGA driver.
- Important symbols: fixed register window size, FPGA register enum, FPGA type enum, `struct upboard_fpga_data`, and `struct upboard_fpga` with regmap plus control/data GPIO descriptors.
- Dependencies/integration: parent driver owns a regmap and several GPIO lines used to enable/reset/clear/strobe serial-style access to the device.
- Risks: transport details are implicit in the GPIO members, not expressed by helper APIs here; correctness depends on the selected `regmap_config` in `upboard_fpga_data`.
- Study notes: `firmware_version` and `type` are the obvious feature-dispatch fields for child functionality.
