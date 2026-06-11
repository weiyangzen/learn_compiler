# Research: sources/bpf-next/drivers/net/wireless/ath/ath12k/wifi7/mhi.c

Source group: `group-002744-340014469737`
Grouped report: `Docs/researches/groups/group-002744-340014469737_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/wifi7/mhi.c`
- Purpose: defines MHI controller/channel/event configurations for QCN9274 and WCN7850-family devices.
- Important symbols: `ath12k_wifi7_mhi_channels_qcn9274`, `ath12k_wifi7_mhi_events_qcn9274`, `ath12k_wifi7_mhi_config_qcn9274`, and the analogous WCN7850 arrays/config.
- Dependencies: includes generic `../mhi.h` plus local `mhi.h`; uses kernel MHI config structs and DMA direction enums.
- Integration role: each hardware-parameter entry in `hw.c` points to one of these controller configs to drive firmware transport setup.
- Risks: these are pure static tables, so mistakes are silent until runtime. WCN7850 and QCN9274 differ materially in `max_channels`, `timeout_ms`, `buf_len`, and channel element counts; mismatches with firmware expectations would be disruptive.
- Study notes: only IPCR channels 20/21 are configured here; event ring 1 is shared by both directions.
