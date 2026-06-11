# Research: sources/bpf-next/drivers/net/wireless/ath/reg.h

Source group: `group-002766-e54f15e7ce2a`
Grouped report: `Docs/researches/groups/group-002766-e54f15e7ce2a_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/reg.h`
- Purpose: Shared ATH register offset/bit definitions for stats, BSSID mask, and key-cache programming.
- Important symbols: `AR_STA_ID*`, `AR_BSSMSK*`, cycle-counter regs, `AR_KEYTABLE_*`.
- Dependencies/config: Pure macro header.
- Integration role: Consumed by `hw.c` and `key.c`; these definitions are hardware-programming ABI.
- Risks: Any mismatch in offsets/bit meanings would corrupt hardware state; this file is low-level and tightly coupled to `common->ops->write/read`.
- Study notes: Key-table entry stride is 32 bytes; reserved entries and type values are encoded here.
