# Research: sources/bpf-next/drivers/net/wireless/ath/ath6kl/hif.c

Source group: `group-002750-4ed49cbbe3e3`
Grouped report: `Docs/researches/groups/group-002750-4ed49cbbe3e3_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath6kl/hif.c`
- Purpose: transport-independent HIF control logic for mailbox interrupt handling, scatter request submission, firmware-crash dump extraction, and device interrupt masking/unmasking/setup.
- Important symbols/configuration: `ath6kl_hif_rw_comp_handler`, `ath6kl_hif_poll_mboxmsg_rx`, `ath6kl_hif_rx_control`, `ath6kl_hif_submit_scat_req`, `ath6kl_hif_intr_bh_handler`, interrupt enable/disable helpers, and crash dump path `ath6kl_hif_dump_fw_crash`.
- Dependencies: relies on `hif-ops.h` wrappers for actual bus I/O, `core.h` for target-type/address translation and recovery hooks, `target.h` for register macros, `trace.h`, and HTC via `ath6kl_htc_rxmsg_pending_handler`.
- Integration role: this is the bridge between raw host-interface interrupts/registers and HTC-level packet handling. It reads the target IRQ status table, dispatches mailbox/CPU/error/counter interrupts, and coordinates target crash recovery.
- ABI/protocol-relevant details: register access layout assumes `struct ath6kl_irq_proc_registers` memory layout from `hif.h`; crash dump discovery reads the host-interest failure-state pointer and then dumps 60 32-bit values via diagnostic reads.
- Risks: interrupt handling mixes locking, synchronous bus access, and firmware state assumptions; polling loops and `mdelay()` are latency-sensitive; scatter path may need bounce-buffer copying for virtual scatter mode; crash handling depends on target memory pointers being valid.
- Study notes: follow `proc_pending_irqs()` first; it is the main control loop. Then read `ath6kl_hif_submit_scat_req()` to understand how HTC bundling turns into HIF scatter transfers.
