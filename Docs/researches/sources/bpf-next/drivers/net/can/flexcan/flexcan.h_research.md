# Research: sources/bpf-next/drivers/net/can/flexcan/flexcan.h

Source group: `group-002356-ec1278cee5dc`
Grouped report: `Docs/researches/groups/group-002356-ec1278cee5dc_research.md`

## `sources/bpf-next/drivers/net/can/flexcan/flexcan.h`
- Purpose: shared private header for the FlexCAN driver family, defining quirk bits, private driver state, and capability helpers used by core and ethtool code.
- Important symbols/configuration: quirk bitfield constants encode IP limitations/features such as broken warning/passive IRQs, mailbox vs FIFO RX, FD/ECC support, stop-mode setup methods, mailbox count, and secondary IRQ lines; `struct flexcan_priv` holds CAN core state, RX offload, MMIO pointers, clocks, transceiver handles, masks, IRQ numbers, and endianness-aware `read/write` callbacks.
- Dependencies: includes `linux/can/rx-offload.h`; references forward-declared MMIO structs defined in `flexcan-core.c`; declares external `flexcan_ethtool_ops`.
- Integration role: central contract between source files. The inline helpers abstract “supported” vs “currently active” RX features from raw quirk bits, which ethtool and core logic both consume.
- Risks: `devtype_data` is copied into `flexcan_priv` and later mutated, so quirk bits are both hardware description and runtime mode state; any new quirk must be audited across probe, open, RX setup, PM, and ethtool code paths.
- Study notes: the capability helpers clarify a key design choice: mailbox support, RTR-over-mailbox support, and active mailbox mode are distinct states.
