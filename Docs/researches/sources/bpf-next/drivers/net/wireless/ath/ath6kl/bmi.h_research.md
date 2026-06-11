# Research: sources/bpf-next/drivers/net/wireless/ath/ath6kl/bmi.h

Source group: `group-002749-5866ec690c2a`
Grouped report: `Docs/researches/groups/group-002749-5866ec690c2a_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath6kl/bmi.h`
- Purpose: BMI protocol contract and public API.
- Important symbols: command IDs `BMI_*`, timeout `BMI_COMMUNICATION_TIMEOUT`, target identifiers `TARGET_TYPE_AR6003/AR6004`, packed `struct ath6kl_bmi_target_info`, convenience macros `ath6kl_bmi_write_hi32()` and `ath6kl_bmi_read_hi32()`, and all BMI function prototypes.
- Dependencies: host-interest addressing helpers (`ath6kl_get_hi_item_addr`, `HI_ITEM()`), endian helpers, and the implementation in `bmi.c`.
- Integration role: protocol specification embedded in source, used by the rest of ath6kl boot logic and likely by code that patches host-interest items.
- Risks: the comments define wire semantics that callers must obey exactly, especially “BMI only once during bootup” and mailbox/credit flow control. Macro helpers hide BMI calls inside statement expressions.
- Study notes: this header is unusually valuable as documentation; read it before `bmi.c` because it defines the intended request/response formats and lifecycle.
