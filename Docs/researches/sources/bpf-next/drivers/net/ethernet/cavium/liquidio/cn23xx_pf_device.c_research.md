# Research: sources/bpf-next/drivers/net/ethernet/cavium/liquidio/cn23xx_pf_device.c

Source group: `group-002423-1d8a899681d0`
Grouped report: `Docs/researches/groups/group-002423-1d8a899681d0_research.md`

## `sources/bpf-next/drivers/net/ethernet/cavium/liquidio/cn23xx_pf_device.c`
- Purpose: CN23xx Physical Function hardware backend for LiquidIO, covering reset, queue programming, interrupts, SR-IOV/PF-VF mailboxing, BAR1 mapping, and firmware/VF coordination.
- Important symbols: PF setup entry `setup_cn23xx_octeon_pf_device()`, queue/global register setup (`cn23xx_pf_setup_global_input_regs/output_regs`), mailbox support (`cn23xx_setup_pf_mbox`, `cn23xx_pf_mbox_thread`), interrupt handlers (`cn23xx_interrupt_handler`, `cn23xx_pf_msix_interrupt_handler`), SR-IOV sizing `cn23xx_sriov_config()`, and VF control helpers `cn23xx_tell_vf_its_macaddr_changed()` / `cn23xx_get_vf_stats()`.
- Dependencies: LiquidIO core types/functions (`octeon_device`, queue structs, mailbox helpers, config macros), CN23xx PF register definitions, PCI config/MMIO, workqueues/delayed work, SR-IOV compile option, and kernel timing primitives.
- Integration role: fills `oct->fn_list` with CN23xx PF-specific operations so higher-level LiquidIO code can stay chip-agnostic; also computes PF/VF ring layout and mailbox semantics used by VFs and firmware.
- Risks: many hardware-reset paths rely on polling loops and specific revision behavior; queue reset code reuses a single `loop` counter across iterations in some paths; mailbox handling differs materially before/after rev 1.1; `cn23xx_get_pf_num()` has a fallback path for broken virtual environments and can still fail to determine PF number; `cn23xx_get_vf_stats()` uses timeout polling and cancels mailbox request on failure.
- Study notes: start with `setup_cn23xx_octeon_pf_device()` to see the function-pointer contract, then read `cn23xx_sriov_config()`, register setup, interrupt paths, and finally mailbox/VF utility routines.
