# Research: sources/bpf-next/drivers/staging/rtl8723bs/include/rtl8723b_xmit.h

Source group: `group-003349-ad2c148a9a70`
Grouped report: `Docs/researches/groups/group-003349-ad2c148a9a70_research.md`

## `sources/bpf-next/drivers/staging/rtl8723bs/include/rtl8723b_xmit.h`
- Purpose/role: 8723B transmit descriptor ABI plus SDIO transmit entry points. It defines queue select values, many descriptor bit positions, `struct txdesc_8723b`, RX/TX status access macros using LE bit extractors, rate codes, and functions such as `rtl8723b_update_txdesc`, `rtl8723bs_hal_xmit`, `rtl8723bs_xmit_thread`, `BWMapping_8723B`, `SCMapping_8723B`.
- Risks/study: this header mixes C bitfield structs and explicit bit-manipulation macros for the same hardware format; the macro path is safer for layout portability. Changes here affect DMA descriptors directly, so checksum, ownership, queue select, and rate fields must be treated as hardware ABI.
