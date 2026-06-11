# Research: sources/bpf-next/drivers/iio/adc/xilinx-ams.c

Source group: `group-001938-ae628ffcd70a`
Grouped report: `Docs/researches/groups/group-001938-ae628ffcd70a_research.md`

## `sources/bpf-next/drivers/iio/adc/xilinx-ams.c`
- Purpose: IIO driver for Xilinx ZynqMP AMS, covering PS, PL, and controller-side monitor channels plus threshold events.
- Important symbols/config: `struct ams` tracks three MMIO windows, alarm masks, delayed unmask work, and locks. Channel construction is macro-heavy (`AMS_PS_CHAN_*`, `AMS_PL_CHAN_*`, `AMS_CTRL_CHAN_*`). Firmware parsing dynamically builds channels from compatible fwnodes and optional external PL auxiliary channel nodes.
- Dependencies: platform/OF or generic fwnode firmware, clock, IRQ, delayed work, IIO events, `fwnode_iomap()` child mappings for `"xlnx,zynqmp-ams"`, `"xlnx,zynqmp-ams-ps"`, and `"xlnx,zynqmp-ams-pl"`.
- Integration role: provides raw reads, scale/offset reporting, labels, event enable/value controls, interrupt-driven alarm delivery, and continuous sequencing across PS/PL sensor groups.
- Risks: event-to-channel lookup assumes hardware event IDs always map to a declared channel; unmask logic is nontrivial because alarms are level-sensitive and temporarily masked in IRQ context; runtime scale for PL user supplies depends on `CONFIG4` bits.
- Study notes: the main control flow is `ams_parse_firmware()` -> `ams_init_device()` -> `ams_enable_channel_sequence()`. Alarm masking/unmasking is the hardest part and mirrors the same pattern used in XADC.
