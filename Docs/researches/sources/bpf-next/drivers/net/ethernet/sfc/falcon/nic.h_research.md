# Research: sources/bpf-next/drivers/net/ethernet/sfc/falcon/nic.h

Source group: `group-002640-014b7d991b8f`
Grouped report: `Docs/researches/groups/group-002640-014b7d991b8f_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/falcon/nic.h`
Purpose: Falcon-family NIC support header layered on top of the generic driver model, adding Falcon-specific revision IDs, board/SPI/NIC-private data, queue/event helpers, and public prototypes.

Important symbols/configuration: `ef4_event_present()` uses a two-dword all-ones test to avoid DMA reordering issues; `ef4_nic_may_push_tx_desc()` implements the queue-empty heuristic behind TX push optimization; `PHY_TYPE_*`, `FALCON_XMAC_LOOPBACKS`, `EF4_PAGE_SIZE`, `EF4_BUF_SIZE`, and `FALCON_STAT_*` enumerate Falcon-specific capabilities/state. `struct falcon_board_type`, `struct falcon_board`, `struct falcon_spi_device`, and `struct falcon_nic_data` capture board/peripheral/private state.

Dependencies/integration role: includes `net_driver.h` and declares the Falcon-specific implementations that populate `ef4_nic_type` callbacks: TX/RX/event paths, filter ops, interrupts, stats, resets, and buffer helpers. This is the Falcon-specific facade used by other source files in the subset.

Risks: several helpers rely on subtle invariants, especially queue empty detection and TX push safety. The private-data model (`efx->nic_data` cast to `falcon_nic_data`) is unchecked and easy to misuse if revision/type setup is wrong. Many declarations imply behavior controlled elsewhere, so the header alone is not enough to validate correctness.

Study notes: start with the inline event/TX/RX helpers and `falcon_nic_data`; they explain how the generic `ef4_nic` object is specialized for Falcon hardware and boards.
