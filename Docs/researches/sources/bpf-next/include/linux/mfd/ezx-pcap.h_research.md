# Research: sources/bpf-next/include/linux/mfd/ezx-pcap.h

Source group: `group-003775-13f360cf1a6a`
Grouped report: `Docs/researches/groups/group-003775-13f360cf1a6a_research.md`

## `sources/bpf-next/include/linux/mfd/ezx-pcap.h`
Purpose: interface and register/bit definitions for the Motorola EZX PCAP2 PMIC/audio/ADC companion chip. Important symbols: platform/subdevice descriptors (`struct pcap_subdev`, `struct pcap_platform_data`), core accessors like `ezx_pcap_read/write/set_bits()`, IRQ translation helpers, async ADC entrypoint, register numbers, interrupt IDs, regulator IDs, and large bitfield sets for battery, ADC, bus control, LED, and RTC blocks. Dependencies/integration: exported opaque `struct pcap_chip` is shared across board code and function drivers; raw register protocol encodes address/op/value in a 32-bit word. Risks/study notes: the register namespace mixes shared-port and port-1-only registers, so board-specific access rules matter. Several enums are plain integer IDs rather than typed enums, so users must keep IDs synchronized with driver tables manually.
