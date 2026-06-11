# Research: sources/bpf-next/drivers/hid/intel-ish-hid/ipc/hw-ish.h

Source group: `group-001869-2fc327d68c81`
Grouped report: `Docs/researches/groups/group-001869-2fc327d68c81_research.md`

## `sources/bpf-next/drivers/hid/intel-ish-hid/ipc/hw-ish.h`
- Purpose: hardware-facing declarations for the ISH IPC provider.
- Important symbols: large PCI device ID list, revision constants, packed reset/time-sync payload structs, `struct ish_hw { void __iomem *mem_addr; }`, and exported hardware entry points like `ish_dev_init()` and `ish_hw_start()`.
- Integration role: bridges PCI glue and IPC implementation by defining the hardware-private extension behind `struct ishtp_device`.
- Dependencies: PCI, interrupts, `hw-ish-regs.h`, and transport core type `ishtp-dev.h`.
- Risks: the device-ID table is a maintenance hotspot; missing IDs block support even if the protocol is unchanged.
- Study notes: the packed time-sync structs are used by management messages in `ipc.c`, not by the HID client directly.
