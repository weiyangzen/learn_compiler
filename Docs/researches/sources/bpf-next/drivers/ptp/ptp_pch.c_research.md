# Research: sources/bpf-next/drivers/ptp/ptp_pch.c

Source group: `group-003114-781d9e508c8a`
Grouped report: `Docs/researches/groups/group-003114-781d9e508c8a_research.md`

## `sources/bpf-next/drivers/ptp/ptp_pch.c`
- Purpose: PTP PHC driver for Intel EG20T/LAPIS PCH hardware with direct exported helpers for timestamp channel consumers.
- Important symbols/config: `struct pch_ts_regs`, `DEFAULT_ADDEND`, `TICKS_NS_SHIFT`, `PCH_TSE_*` interrupt bits, and exported accessors such as `pch_tx_snap_read()`, `pch_rx_snap_read()`, `pch_ch_control_write()`, and station-address programming.
- Dependencies: PCI managed enable/iomap, PTP core, shared IRQ handling, non-atomic 64-bit MMIO helpers, and MAC address parsing.
- Integration role: probe enables the device, maps BAR1, registers a PHC, requests IRQ, resets the block, seeds addend/target/event state, and enables Ethernet timestamping selection.
- Risks: external timestamp enablement is software-only booleans with no per-channel hardware mask handling in `ptp_pch_enable()`; ISR reads `asms_hi` for both EXTS channels, so channel semantics depend on hardware layout; station address is a module parameter parsed at load time.
- Study notes: this driver doubles as a small hardware service library because several low-level channel/timestamp accessors are exported for other kernel code.
