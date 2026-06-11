# Research: sources/bpf-next/drivers/scsi/bfa/bfa_hw_cb.c

Source group: `group-003185-fcc76dcd0b97`
Grouped report: `Docs/researches/groups/group-003185-fcc76dcd0b97_research.md`

## `sources/bpf-next/drivers/scsi/bfa/bfa_hw_cb.c`
- Purpose: Crossbow-specific hardware callback layer for interrupt register setup, queue acknowledgement, and MSI-X handler installation.
- Important symbols/configuration: `bfa_hwcb_reginit()` selects `HOSTFN0_*` vs `HOSTFN1_*`; `bfa_hwcb_reqq_ack_msix()` and `bfa_hwcb_rspq_ack_msix()` acknowledge MSI-X queue interrupts; `bfa_hwcb_rspq_ack()` is the non-MSI-X completion-index updater; `bfa_hwcb_msix_getvecs()` defines the Crossbow vector bitmap and expected count (`__HFN_NUMINTS = 13`).
- Dependencies: relies on BAR0 register mapping, `bfi_reg.h` interrupt bit macros, queue CI accessors like `bfa_rspq_ci()`, and common MSI-X handlers (`bfa_msix_all`, `bfa_msix_reqq`, `bfa_msix_rspq`, `bfa_msix_lpu_err`).
- Integration role: plugs ASIC-specific interrupt behavior into `iocfc.hwif`; `bfa_hwcb_isr_mode_set()` swaps the request/response queue ack callbacks depending on MSI-X vs legacy mode.
- Risks: behavior assumes either one shared vector or the full Crossbow vector set; partial MSI-X provisioning is only guarded by `WARN_ON`. `bfa_hwcb_msix_uninstall()` replaces all handlers with a dummy function, so callers must reinstall in the right order after any reset/reinit.
- Study notes: this file is small but important as the Crossbow interrupt ABI. Compare it with `bfa_hw_ct.c` to see which parts are common policy versus ASIC-specific register semantics.
