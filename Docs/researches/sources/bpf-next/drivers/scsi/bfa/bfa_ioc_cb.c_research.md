# Research: sources/bpf-next/drivers/scsi/bfa/bfa_ioc_cb.c

Source group: `group-003186-870ca0b3262b`
Grouped report: `Docs/researches/groups/group-003186-870ca0b3262b_research.md`

## `sources/bpf-next/drivers/scsi/bfa/bfa_ioc_cb.c`
- Purpose: Crossbow (`CB`) ASIC-specific IOC backend. It fills `struct bfa_ioc_hwif_s` with Crossbow implementations for register mapping, firmware compatibility checks, failure synchronization, and PLL init.
- Important symbols/configuration: `bfa_ioc_set_cb_hwif()` installs the backend; `bfa_ioc_cb_firmware_lock()` accepts shared firmware only if versions match or the alternate IOC is disabled; `bfa_ioc_cb_reg_init()` programs register pointers for a 2-function device; sync state is encoded with `BFA_IOC_CB_JOIN_MASK`/`BFA_IOC_CB_FWSTATE_MASK`.
- Dependencies: uses common IOC helpers from `bfa_ioc.h`, register constants from `bfi_reg.h`, and trace macros via `BFA_TRC_FILE`.
- Integration role: this is selected by common IOC attach/init logic for Crossbow adapters, after which all generic IOC operations call through `ioc->ioc_hwif`.
- Hardware behavior: `bfa_ioc_cb_notify_fail()` signals firmware/hardware failure via `err_set`; `bfa_ioc_cb_sync_*()` coordinates dual-function failure handling by manipulating join bits in the IOC state registers; `bfa_ioc_cb_pll_init()` fully resets interrupt state and both PLL control paths.
- Risks: `ioc_firmware_unlock()` and `ioc_isr_mode_set()` are no-ops, so any required cleanup/mode toggling must be handled elsewhere; sync correctness depends on shared MMIO state and exact sequencing; register tables assume only two PCI functions.
- Study notes: compare this file against `bfa_ioc_ct.c` to see how the common `ioc_hwif` contract varies by ASIC generation; the CB path uses simpler join-bit synchronization than CT/CT2.
