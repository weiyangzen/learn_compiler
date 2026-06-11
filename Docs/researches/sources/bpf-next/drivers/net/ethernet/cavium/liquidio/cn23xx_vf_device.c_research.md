# Research: sources/bpf-next/drivers/net/ethernet/cavium/liquidio/cn23xx_vf_device.c

Source group: `group-002423-1d8a899681d0`
Grouped report: `Docs/researches/groups/group-002423-1d8a899681d0_research.md`

## `sources/bpf-next/drivers/net/ethernet/cavium/liquidio/cn23xx_vf_device.c`
- Purpose: CN23xx Virtual Function hardware backend for LiquidIO, handling VF-local queue setup, mailbox handshake with PF, interrupts, and VF-specific enable/disable flows.
- Important symbols: `cn23xx_setup_octeon_vf_device()`, PF/VF handshake `cn23xx_octeon_pfvf_handshake()`, VF FLR request `cn23xx_vf_ask_pf_to_do_flr()`, VF mailbox setup/thread, and VF MSI-X handler `cn23xx_vf_msix_interrupt_handler()`.
- Dependencies: LiquidIO core abstractions, VF register header, mailbox framework, config macros, and PF-provided handshake data in `oct->pfvf_hsword`.
- Integration role: fills the same `oct->fn_list` contract as PF code, but for VF-visible BAR0 registers and PF-mediated control. It also enforces driver major-version compatibility with the PF during handshake.
- Risks: VF queue-reset/setup is sensitive to PF-provided `rings_per_vf`; handshake waits by polling `atomic_t status`; version mismatch hard-fails the VF. Interrupt enable/disable code programs per-queue thresholds directly and assumes queue counts match `num_oqs`.
- Study notes: read `cn23xx_octeon_pfvf_handshake()` early; it explains how the VF learns `pkind`, coprocessor ticks, and compatibility constraints from the PF.
