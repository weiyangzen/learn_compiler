# Research: sources/bpf-next/drivers/net/ethernet/renesas/rcar_gen4_ptp.h

Source group: `group-002632-43f18eb6d292`
Grouped report: `Docs/researches/groups/group-002632-43f18eb6d292_research.md`

## `sources/bpf-next/drivers/net/ethernet/renesas/rcar_gen4_ptp.h`
- Purpose: public API for the standalone Gen4 PTP helper.
- Important symbols: forward declaration of `struct rcar_gen4_ptp_private` and exported helpers for alloc/register/unregister/clock-index/time-read.
- Dependencies/configuration: the header itself is minimal and relies on includers already having kernel type declarations such as `struct platform_device`, `void __iomem`, and `struct timespec64`.
- Integration role: bridges the PTP helper into consumers like the Ethernet switch code.
- Risks/study notes: it is not self-contained; include ordering matters.
