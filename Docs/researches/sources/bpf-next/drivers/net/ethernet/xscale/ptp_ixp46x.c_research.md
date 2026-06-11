# Research: sources/bpf-next/drivers/net/ethernet/xscale/ptp_ixp46x.c

Source group: `group-002676-93dd8e7e51fc`
Grouped report: `Docs/researches/groups/group-002676-93dd8e7e51fc_research.md`

## `sources/bpf-next/drivers/net/ethernet/xscale/ptp_ixp46x.c`
- Purpose/integration: platform PTP clock driver for the IXP46x timer block; exposes `ptp_clock_info` ops, handles external timestamp interrupts, and exports `ixp46x_ptp_find()` for the Ethernet driver.
- Important symbols/config: singleton `struct ixp_clock`, raw systime read/write helpers, ISR translating timer events into `PTP_CLOCK_EXTTS`, and PTP ops for `adjfine`, `adjtime`, `gettime64`, `settime64`, and EXTTS enable.
- Dependencies/study notes: depends on `ixp46x_ts.h`, platform MMIO/IRQs, `cpu_is_ixp46x()`, and the PTP clock core; probe preloads `addend`, target time, and clears the pending timer interrupt bit.
- Risks: implementation is effectively singleton/global, so multiple matching timer instances would overwrite shared state; `ixp46x_ptp_find()` returns `-EPROBE_DEFER` until registration completes, which is why xscale Makefile link order matters.
