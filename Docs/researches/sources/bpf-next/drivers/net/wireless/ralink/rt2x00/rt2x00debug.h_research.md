# Research: sources/bpf-next/drivers/net/wireless/ralink/rt2x00/rt2x00debug.h

Source group: `group-002851-ef5272f6c5c8`
Grouped report: `Docs/researches/groups/group-002851-ef5272f6c5c8_research.md`

## `sources/bpf-next/drivers/net/wireless/ralink/rt2x00/rt2x00debug.h`
- Purpose: compact ABI for per-driver debug register access tables used by the generic debugfs implementation.
- Important symbols: `enum rt2x00debugfs_entry_flags`, `RT2X00DEBUGFS_REGISTER_ENTRY` macro, and `struct rt2x00debug` with CSR/EEPROM/BBP/RF/RFCSR accessors and metadata.
- Dependencies: references `struct rt2x00_dev`; consumed by `rt2x00debug.c` and populated by chip-specific drivers.
- Integration role: lets each driver declare which register spaces exist and how generic debugfs should index them.
- Risks: incorrect `word_base/word_size/word_count` or missing `RT2X00DEBUGFS_OFFSET` semantics would make debugfs address the wrong hardware locations.
- Study notes: this is metadata-only; the actual safety of register access depends entirely on the backend callbacks.
