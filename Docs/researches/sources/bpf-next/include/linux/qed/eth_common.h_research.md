# Research: sources/bpf-next/include/linux/qed/eth_common.h

Source group: `group-003804-a078b0bd23d5`
Grouped report: `Docs/researches/groups/group-003804-a078b0bd23d5_research.md`

## `sources/bpf-next/include/linux/qed/eth_common.h`
Ethernet-specific firmware HSI: version constants, TX/RX descriptor limits, RSS/TPA/filter constants, CQE/BD layouts, tunnel parsing flags, and Ethernet doorbell format. Important symbols are `ETH_HSI_VER_*`, TX/RX BD/CQE structs (`eth_tx_*_bd`, `eth_fast_path_rx_*_cqe`, `union eth_rx_cqe`), queue-zone structs, and enums for CQE types, RSS hash types, tunnel types, and TPA end reasons. It depends on `common_hsi.h` types such as `regpair`, `parsing_and_err_flags`, queue-zone pieces, and shared device limits like `MAX_NUM_VPORTS`. Risks center on descriptor packing and bitfield correctness, especially start-BD conventions, tunnel/LSO metadata, and CQE interpretation; study alongside queue producers/consumers and doorbell writes.
