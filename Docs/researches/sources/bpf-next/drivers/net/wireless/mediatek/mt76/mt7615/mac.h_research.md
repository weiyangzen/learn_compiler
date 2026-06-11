# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7615/mac.h

Source group: `group-002834-8edc24685cab`
Grouped report: `Docs/researches/groups/group-002834-8edc24685cab_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7615/mac.h`
Purpose: descriptor schema and MAC-local data definitions for MT7615-family RX/TX formats, TX status, DFS pattern structs, and WTBL address helper.

Important symbols/configuration:
- RX descriptor groups: `MT_RXD*`, `MT_RXV*` define the hardware packet metadata consumed by `mac.c`.
- TX descriptor/status fields: `MT_TXD*`, `MT_TXS*`, rate encoding macros `MT_TX_RATE_*`.
- Enumerations classify header format, packet type, MCU queue indices, and PHY bandwidth.
- DFS structs `mt7615_dfs_pulse`, `mt7615_dfs_pattern`, `mt7615_dfs_radar_spec` define the in-memory format used for radar configuration.
- `mt7615_mac_wtbl_addr()` computes per-WCID WTBL base.

Dependencies:
- Assumes `struct mt7615_dev` and MT76 register macros are visible via `mt7615.h`.

Integration role:
- Binary layout contract for descriptor encoding/decoding in `mac.c` and beacon offload/MCU packaging in `mcu.c`.
- Encodes the hardware-facing ABI of the data path.

Risks:
- Bitfield definitions must exactly match silicon format; small errors would corrupt RX/TX interpretation globally.
- Some macros have overloaded meaning across chips/transports; callers must know whether MT7663/USB differences apply.

Study notes:
- Keep this open while reading `mac.c`; almost every complex parse/write path is a direct application of these fields.
- The file is declarative, but it defines most of the driver’s hardware packet ABI.
