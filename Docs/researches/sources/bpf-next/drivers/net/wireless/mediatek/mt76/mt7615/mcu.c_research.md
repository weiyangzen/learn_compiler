# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7615/mcu.c

Source group: `group-002834-8edc24685cab`
Grouped report: `Docs/researches/groups/group-002834-8edc24685cab_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7615/mcu.c`
Purpose: MCU transport, firmware loading, power-ownership control, event dispatch, and command construction for MT7615/MT7622/MT7663.

Important symbols/configuration:
- Message framing/parsing: `mt7615_mcu_fill_msg()`, `mt7615_mcu_parse_response()`, `mt7615_mcu_send_message()`.
- Firmware paths diverge by chip/firmware generation:
  - MT7615: ROM patch + N9 + CR4.
  - MT7622: patch + N9 only.
  - MT7663: v3-style region trailers and optional offload firmware selection via module param `prefer_offload_fw`.
- `struct mt7615_mcu_ops` tables (`wtbl_update_ops`, `sta_update_ops`, `uni_update_ops`) abstract firmware-generation differences in BSS/STA/BA/update flows.
- Event handling covers radar, CSA, scan completion, ROC, beacon loss, BSS absence, firmware logs, and coredump streaming.

Dependencies:
- Firmware loader APIs, mt76 MCU core, Connac helper builders, EEPROM/mac definitions, PM register control, and some SoC regmap hooks (`mt7622_trigger_hif_int`).

Integration role:
- It is the control-plane backend for almost every high-level action in `main.c` and `init.c`.
- Also owns firmware/driver power ownership transitions (`drv_pmctrl`, `fw_pmctrl`) used by runtime PM.

Risks:
- Firmware generation selection changes both image names and control protocol (`mcu_ops` table); a mismatch would break most runtime operations.
- Many commands are chip-specific and rely on packed structs with exact layout.
- Firmware download/startup paths use strict state polls and semaphore control; failures can leave the device partially initialized.
- MT7663 offload firmware choice is runtime-configurable by module param, which affects behavior surface substantially.

Study notes:
- Best read as layers:
  1. MCU message framing/parsing.
  2. Firmware load/init.
  3. Event dispatch.
  4. High-level command helpers for EEPROM, channel, BA, beacon offload, PM, DFS, power tables.
- The `mcu_ops` indirection is the key to understanding how one codebase supports multiple firmware protocols.
