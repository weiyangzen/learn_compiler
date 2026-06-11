# Research: sources/bpf-next/drivers/scsi/aacraid/src.c

Source group: `group-003171-4af219f359d2`
Grouped report: `Docs/researches/groups/group-003171-4af219f359d2_research.md`

## `sources/bpf-next/drivers/scsi/aacraid/src.c`
- Purpose: transport/backend for PMC SRC/SRCv controllers, including MSI/MSI-X and INTx interrupt modes, RRQ-based completions, multi-vector routing, native HBA submission, sync command handling, and soft/IOP reset logic.
- Important symbols: `aac_src_intr_message()`, `src_sync_cmd()`, `aac_src_start_adapter()`, `aac_src_deliver_message()`, `aac_src_restart_adapter()`, `aac_src_init()`, `aac_srcv_init()`, `aac_src_soft_reset()`, `aac_src_access_devreg()`, `aac_src_get_sync_status()`.
- Dependencies: SRC MMIO windows/BAR layouts, RRQ arrays and vector accounting in `struct aac_dev`, native HBA request formats, firmware option bits from supplement adapter info, and common interrupt/completion code in `dpcsup.c`/`commsup.c`.
- Integration role: this is the most feature-rich backend and the only one in this subset that fully handles message types 1/2/3, firmware-managed AIFs for both ARC and SA firmware, and multi-queue completion steering.
- Risks: interrupt-mode state can flip dynamically (`msi_enabled`, INTx fallback, sync-bit/AIF-bit clearing); request handles and TMF IDs are overloaded with vector bits in the upper 16 bits; reset code can issue `DROP_IO`, force INTx, clear OMR, and perform hardware soft reset depending on firmware state; init also has flash-update wait logic and special handling for `sa_firmware`.
- Study notes: read `aac_src_init()` and `aac_srcv_init()` together; they share the model but differ in BAR layout, supported comm type (`TYPE1` vs `TYPE2/3`), reset strategy, and how MSI-X/vectorized completion becomes active.
