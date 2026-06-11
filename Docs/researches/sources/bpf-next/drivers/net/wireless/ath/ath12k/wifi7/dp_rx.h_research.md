# Research: sources/bpf-next/drivers/net/wireless/ath/ath12k/wifi7/dp_rx.h

Source group: `group-002742-bee3e9afc54f`
Grouped report: `Docs/researches/groups/group-002742-bee3e9afc54f_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/wifi7/dp_rx.h`
- Purpose: declaration header for Wi-Fi 7 RX datapath APIs.
- Important symbols/config: exports fast-path RX handlers, REO queue helpers, RXDMA ring setup helpers, fragment cleanup, qref setup/reset, REO cache flush/update, and MPDU-validity check.
- Dependencies: `../core.h`, `../dp_rx.h`, and Wi-Fi 7 `hal_rx_desc.h`; relies on many ath12k core types being visible.
- Integration role: binds generic datapath/core code to Wi-Fi 7-specific RX and REO implementations.
- Risks: broad surface area means call ordering matters, but that is not expressed in the header.
- Study notes: this header is a useful index to the main responsibilities implemented in `dp_rx.c`.
