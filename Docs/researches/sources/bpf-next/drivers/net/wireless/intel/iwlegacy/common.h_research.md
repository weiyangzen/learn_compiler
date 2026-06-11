# Research: sources/bpf-next/drivers/net/wireless/intel/iwlegacy/common.h

Source group: `group-002800-d4a7ac558300`
Grouped report: `Docs/researches/groups/group-002800-d4a7ac558300_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlegacy/common.h`
- Purpose: central header for the `iwlegacy` DVM-era Intel driver; it defines the driver’s main state object (`struct il_priv`), DMA queue models, EEPROM/NVM layout, firmware image descriptors, station/rate-control state, calibration state, interrupt/status bits, and most cross-file function prototypes.
- Important symbols/configuration: `struct il_priv` is the integration hub; `struct il_ops` virtualizes hardware-family differences; `struct il_cfg` carries per-device configuration; queue/RX/TX primitives (`struct il_queue`, `struct il_tx_queue`, `struct il_rx_queue`, `struct il_tfd`) describe DMA ABI; EEPROM constants and packed structs (`struct il_eeprom_*`) define on-device binary layout; rate-control enums/macros and `struct il_lq_sta` define the legacy RS algorithm state.
- Dependencies/integration: includes Linux PCI/interrupt/LED/mac80211 headers plus local `commands.h`, `csr.h`, `prph.h`; almost every `.c` file will depend on this contract, and inline helpers here wrap register access, queue bookkeeping, station lookup, interrupt masking, and state-bit tests.
- Risks/study notes: this file mixes policy, hardware ABI, and inline MMIO helpers, so silent breakage is easy if a packed struct, queue size, status bit, or register access path changes. There are duplicated-looking semaphore timeout macros (`IL_EEPROM_*` and later `EEPROM_*`), heavy compile-time feature branching, and many invariants assumed but only documented in comments (power-of-two queue sizes, firmware command sizes, lock ordering, endian-sensitive EEPROM data).
