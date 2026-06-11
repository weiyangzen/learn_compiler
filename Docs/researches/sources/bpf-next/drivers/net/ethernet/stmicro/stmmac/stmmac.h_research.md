# Research: sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/stmmac.h

Source group: `group-002655-c16116659d24`
Grouped report: `Docs/researches/groups/group-002655-c16116659d24_research.md`

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/stmmac.h`
Purpose: main private driver header defining runtime state (`struct stmmac_priv`), queue/channel structures, RSS/PPS/EST/FPE/flow entries, and driver-wide function declarations. Important symbols are `struct stmmac_priv`, `struct stmmac_tx_queue`, `struct stmmac_rx_queue`, `struct stmmac_tc_entry`, and configuration/state enums and flags. Dependencies include Linux netdev/PTP/XDP/page-pool/BPF APIs plus `common.h`; almost every source file in this subset consumes it. Risks/study notes: this is the internal data-model hub, so field layout changes cascade widely; many feature areas coexist here, making lifetime/locking relationships worth studying before modifying queue, timestamp, or TC paths.
