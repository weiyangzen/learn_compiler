# Research: sources/bpf-next/drivers/ntb/msi.c

Source group: `group-002929-cea29a979795`
Grouped report: `Docs/researches/groups/group-002929-cea29a979795_research.md`

## `sources/bpf-next/drivers/ntb/msi.c`
- **Purpose:** Generic NTB MSI support library that reserves peer MWs for MSI writes, exposes descriptor setup, allocates local MSI IRQs, and lets peers trigger them by MMIO writes.
- **Important symbols/config:** `struct ntb_msi` stores mapped peer MWs plus valid address range (`base_addr`/`end_addr`) for local MSI descriptors. `ntb_msi_init()` maps the last outbound MW per peer. `ntb_msi_setup_mws()` sets the highest inbound MW for each peer to the local MSI target address. `struct ntb_msi_desc` is populated from `msi_desc->msg`.
- **Dependencies:** Depends on generic NTB peer MW APIs, Linux MSI descriptor APIs (`msi_descs_lock`, `msi_first_desc`, `msi_for_each_desc`), devres-managed mappings/IRQs, and PCI device MSI state.
- **Integration role:** Shared helper layer for NTB clients such as transport and test code. `ntbm_msi_request_threaded_irq()` binds an unused MSI IRQ to a callback and installs a `write_msi_msg` hook so descriptor changes propagate back to NTB users.
- **Risks:** `ntb_msi_setup_mws()` assumes the chosen MWs are available and alignable across all peers; it also clears translations on error, but the rollback loop uses `peer_widx = ntb_peer_highest_mw_idx(ntb, peer)` inside a loop over `i`, which is easy to misread and deserves verification. `ntb_msi_peer_trigger()` trusts `peer` and `addr_offset` to index the mapped peer MW correctly.
- **Study notes:** Read this alongside clients that exchange `struct ntb_msi_desc` over scratchpads or doorbells. The key design is “publish local MSI target via NTB-managed MW, then remote side writes descriptor data into that window”.
