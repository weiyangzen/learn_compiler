# Research: sources/bpf-next/drivers/input/mouse/elantech.h

Source group: `group-002027-2b4e6041a859`
Grouped report: `Docs/researches/groups/group-002027-2b4e6041a859_research.md`

## `sources/bpf-next/drivers/input/mouse/elantech.h`
Purpose: Elantech protocol constants, packet type IDs, bus flags, firmware helpers, and private state structures shared with the implementation. Important symbols include query/register command IDs, retry/readback timing constants, range/pressure defaults, `ETP_NEW_IC_SMBUS_HOST_NOTIFY()`, `struct elantech_device_info`, and `struct elantech_data` holding cached registers, MT slots, parity table, and optional TrackPoint device. Dependencies are `psmouse` and input types; the function pointers in `elantech_device_info` let the C file choose Synaptics-style versus Elantech-style command transport early. Integration role: the header defines the ABI between `elantech.c` and `psmouse-base.c` via `elantech_detect()`, `elantech_init_ps2()`, `elantech_init()`, and `elantech_init_smbus()`. Risks/study notes: many semantics are firmware-version driven rather than type-safe enums, and `ETP_NEW_IC_SMBUS_HOST_NOTIFY()` is central to the SMBus branch decision.
