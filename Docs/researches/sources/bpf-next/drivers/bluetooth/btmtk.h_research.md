# Research: sources/bpf-next/drivers/bluetooth/btmtk.h

Source group: `group-001073-da25850831eb`
Grouped report: `Docs/researches/groups/group-001073-da25850831eb_research.md`

## `sources/bpf-next/drivers/bluetooth/btmtk.h`
- Purpose: common MediaTek Bluetooth protocol/header definitions and exported APIs.
- Important symbols/configuration: firmware path macros, WMT opcodes/status enums, MMIO/UHW register constants, ISO interface constants, coredump markers, and driver state bits like `BTMTK_TX_WAIT_VND_EVT` and `BTMTK_ISOPKT_RUNNING`.
- Protocol structs: packed WMT command/event headers, register read/write payloads, sleep/wake/SCO config payloads, and runtime container types `btmtk_coredump_info` and `btmtk_data`.
- Integration role: shared ABI between `btmtk.c`, `btmtksdio.c`, and USB callers; also provides `#if IS_ENABLED(CONFIG_BT_MTK)` stubs so callers can compile without the full implementation.
- Dependencies: HCI core, USB types, skb handling, endian helpers through the included kernel headers in users.
- Risks: many magic register addresses and opcode numbers live here, so transport code correctness depends on using the right chip family with the right helper flow; `btmtk_data` mixes transport-neutral and USB-specific fields.
- Study notes: treat this as the contract layer; the stubbed inline fallbacks show which entry points external drivers are expected to call.
