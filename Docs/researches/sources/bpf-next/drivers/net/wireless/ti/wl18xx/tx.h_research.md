# Research: sources/bpf-next/drivers/net/wireless/ti/wl18xx/tx.h

Source group: `group-002915-5d72391fdd46`
Grouped report: `Docs/researches/groups/group-002915-5d72391fdd46_research.md`

## `sources/bpf-next/drivers/net/wireless/ti/wl18xx/tx.h`
Defines wl18xx TX memory/block constants, status-byte bit layout, the “not padded” control bit, and the wide-channel firmware rate-policy flag. Its main integration role is shared constants for TX descriptor filling in `main.c` and completion parsing in `tx.c`. Study note: `WL18XX_TX_HW_BLOCK_SIZE` and spare-block constants directly affect firmware memory accounting and key-handling behavior.
