# Research: sources/bpf-next/drivers/scsi/bfa/bfa_ioc_ct.c

Source group: `group-003186-870ca0b3262b`
Grouped report: `Docs/researches/groups/group-003186-870ca0b3262b_research.md`

## `sources/bpf-next/drivers/scsi/bfa/bfa_ioc_ct.c`
- Purpose: Catapult (`CT`) and Catapult-2 (`CT2`) ASIC-specific IOC backend. It provides firmware reference counting, register mapping for wider function layouts, failure synchronization, interrupt-mode setup, and generation-specific PLL/clock/NFC bring-up.
- Important symbols/configuration: `bfa_ioc_set_ct_hwif()` and `bfa_ioc_set_ct2_hwif()` install separate backends; `bfa_ioc_ct_firmware_lock()` uses `ioc_usage_sem_reg` and `ioc_usage_reg` as a shared firmware-use refcount; `ioc_fail_sync` encodes “sync required” and “sync acknowledged” bitmaps via `BFA_IOC_SYNC_REQD_SH`.
- Dependencies: same common IOC contract as `bfa_ioc_cb.c`, plus extensive `bfi_reg.h` register definitions for CT/CT2 PLL, NFC, mailbox, and personality registers.
- Integration role: this file is the hardware-specific half of common IOC lifecycle code for newer ASICs, including CNA/FCoE-aware failure signaling (`ll_halt` vs `err_set`) and port mapping based on personality registers rather than PCI function number.
- Hardware behavior: `bfa_ioc_ct_reg_init()` supports 4 PCI functions and two ports; `bfa_ioc_ct2_reg_init()` switches to CT2-specific register blocks and read-status handling; `bfa_ioc_ct2_poweron()` works around MSI-X vector-table setup when no ASIC block is present; `bfa_ioc_ct2_pll_init()` contains the most complex bring-up path, with NFC halt/resume/reset branches and BIOS ATC workaround.
- Risks: synchronization logic is denser than CB and easier to break; direct MMIO sequencing, polling loops, and magic register values are highly hardware-coupled; several branches depend on firmware/NFC state values and undocumented constants.
- Study notes: focus on three layers separately: firmware lock/refcount, fail-sync bitmap protocol, and PLL/NFC initialization. CT2 adds extra complexity around flash/NFC state and is the more failure-prone path to reason about.
