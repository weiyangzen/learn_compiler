# Research: sources/bpf-next/drivers/net/wireless/broadcom/b43/radio_2057.h

Source group: `group-002778-8da6ed1f6986`
Grouped report: `Docs/researches/groups/group-002778-8da6ed1f6986_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/b43/radio_2057.h`
- Purpose: register definitions and channel-table data structures for the 2057 radio family.
- Important symbols: a dense register map from global analog/RFPLL blocks through per-core TX/RX blocks; `R2057v7_*` defines extend the register space for later revisions; `R2057_VCM_MASK` is a small shared field mask; structs `b43_nphy_chantabent_rev7` and `b43_nphy_chantabent_rev7_2g` define the per-frequency programming payloads.
- Dependencies: `linux/types.h`; `tables_nphy.h` for `struct b43_phy_n_sfo_cfg`; implementation-side dependency on `struct b43_wldev`.
- Integration role: this header provides the symbolic register numbering that `radio_2057.c` tables conceptually target, and it defines the ABI that channel-switch code consumes after lookup.
- Risks: register names are highly hardware-specific and mostly untyped byte fields, so there is little compile-time protection against mixing 2G/5G or core0/core1 registers. The `*_NU` suffixes imply “not used” or uncertain semantics, but they remain part of the exposed map.
- Study notes: unlike 2056, the register space is flatter: one numeric address space with per-core regions. The two channel-table structs differ only by whether 5 GHz-specific tuning bytes are present, which is a good cue for how callers must branch.
