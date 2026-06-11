# Research: sources/bpf-next/drivers/staging/rtl8723bs/include/wifi.h

Source group: `group-003349-ad2c148a9a70`
Grouped report: `Docs/researches/groups/group-003349-ad2c148a9a70_research.md`

## `sources/bpf-next/drivers/staging/rtl8723bs/include/wifi.h`
- Purpose/role: low-level 802.11 frame/control definitions used by the driver. It provides frame subtype constants, bit twiddling macros for headers/sequence/QoS fields, address derivation helpers (`get_da`, `get_sa`, `get_hdr_bssid`), HT/WMM frame element structs, P2P state enums, and regulatory structs.
- Risks/study: many macros write directly through casted `__le16 *` pointers and assume exact header offsets, so alignment/endian correctness matters. This header underpins parsing/construction across TX, RX, and MLME, making it one of the highest-blast-radius files in the subset.
