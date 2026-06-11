# Research: sources/bpf-next/drivers/net/wireless/ath/ath12k/wifi7/hal_tx.c

Source group: `group-002744-340014469737`
Grouped report: `Docs/researches/groups/group-002744-340014469737_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/wifi7/hal_tx.c`
- Purpose: implements minimal TX HAL helpers for programming TCL command descriptors and the default DSCP-to-TID hardware table.
- Important symbols: `dscp2tid()`, `ath12k_wifi7_hal_tx_cmd_desc_setup()`, `ath12k_wifi7_hal_tx_set_dscp_tid_map()`, `DSCP_TID_MAP_TBL_ENTRY_SIZE`.
- Dependencies: uses `hal_tx.h`, shared HAL register macros, `ath12k_hif_read32/write32`, endian/bitfield encoders, and descriptor types from `hal_desc.h`.
- Integration role: descriptor setup feeds SW2TCL rings; DSCP/TID programming initializes per-bank QoS mapping in TCL hardware.
- Risks: `ath12k_wifi7_hal_tx_cmd_desc_setup()` ignores `ab`; that is harmless but suggests generic signature reuse. The DSCP map builder packs 8 three-bit TIDs into 3 bytes and then writes 32-bit chunks via `*(u32 *)&hw_map_val[i]`, which is compact but aliasing/alignment-sensitive and worth checking on strict architectures.
- Study notes: the DSCP mapping is intentionally simple: DSCP high 3 bits become TID. The function toggles a global program-enable bit before and after table writes.
