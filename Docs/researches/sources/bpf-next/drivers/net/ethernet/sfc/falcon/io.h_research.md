# Research: sources/bpf-next/drivers/net/ethernet/sfc/falcon/io.h

Source group: `group-002640-014b7d991b8f`
Grouped report: `Docs/researches/groups/group-002640-014b7d991b8f_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/falcon/io.h`
Purpose: low-level MMIO/SRAM access helpers for Falcon/EF10, with hardware-specific locking rules baked into the API.

Important symbols/configuration: `_ef4_writeq/_ef4_readq`, `_ef4_writed/_ef4_readd` are raw primitives; `ef4_writeo/ef4_reado` handle 128-bit CSRs under `efx->biu_lock`; `ef4_sram_writeq/ef4_sram_readq` serialize 64-bit SRAM access; `ef4_writed` is the unlocked 32-bit/special-doorbell path. Page-mapped helpers use `EF4_VI_PAGE_SIZE` and `EF4_PAGED_REG`. `BUILD_BUG_ON_ZERO` in `ef4_writeo_page`, `ef4_writed_page`, and `ef4_writed_page_locked` constrains callers to known-safe register offsets.

Dependencies/integration role: depends on `struct ef4_nic`, typed word wrappers (`ef4_oword_t`, `ef4_qword_t`, `ef4_dword_t`), and logging macros supplied elsewhere. It is the central enforcement point for BIU collector hazards described in the file header and is therefore foundational for queue doorbells, register dumps, SRAM tables, and control-plane CSR access.

Risks: correctness depends on using the right helper for the right register width and access semantics. Using unlocked 32-bit writes on ordinary 128-bit CSRs could lose writes; conversely, unnecessary locking on fast paths would hurt performance. The special treatment for RX/TX descriptor update and TIMER_COMMAND reflects hardware errata that are easy to regress if call sites bypass these wrappers.

Study notes: the introductory comment is the key design document. The split between “normal 128-bit CSR,” “64-bit SRAM,” and “special last-dword doorbell” explains many later register definitions and pseudo-register macros in `farch_regs.h`.
