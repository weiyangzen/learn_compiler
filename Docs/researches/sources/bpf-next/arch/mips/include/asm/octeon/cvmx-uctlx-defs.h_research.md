# Research: sources/bpf-next/arch/mips/include/asm/octeon/cvmx-uctlx-defs.h

Source group: `group-000781-c547399cc990`
Grouped report: `Docs/researches/groups/group-000781-c547399cc990_research.md`

## `sources/bpf-next/arch/mips/include/asm/octeon/cvmx-uctlx-defs.h`
Purpose: USB controller/PHY CSR definitions for the UCTL block. Important symbols: `CVMX_UCTLX_*` macros and unions for clock/reset control, EHCI/OHCI behavior, FIFO watermarks, interrupt enable/status, PHY bist, and per-port PHY tuning/control.

Dependencies/integration: register schema for USB host init code; note `block_id` is mostly ignored in address macros here. Risks/study notes: clock/reset and PHY-tuning registers are especially sensitive; misprogramming `clk_rst_ctl` or `uphy_portx_ctl_status` can prevent PHY bring-up.
