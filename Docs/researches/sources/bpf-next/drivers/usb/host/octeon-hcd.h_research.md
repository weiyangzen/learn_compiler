# Research: sources/bpf-next/drivers/usb/host/octeon-hcd.h

Source group: `group-003434-1ec109050a06`
Grouped report: `Docs/researches/groups/group-003434-1ec109050a06_research.md`

## `sources/bpf-next/drivers/usb/host/octeon-hcd.h`
- Purpose: hardware ABI header for the Octeon USB host block, defining register address macros and documented bitfield unions for core, host-channel, clock, DMA, and PHY-adjacent CSRs.
- Important symbols/config: `CVMX_USBCX_*` and `CVMX_USBNX_*` macros compute per-block CSR addresses; unions such as `cvmx_usbcx_gintsts`, `cvmx_usbcx_hccharx`, `cvmx_usbcx_hctsizx`, `cvmx_usbcx_hprt`, `cvmx_usbnx_clk_ctl`, and `cvmx_usbnx_usbp_ctl_status` expose exact bit layouts used throughout `octeon-hcd.c`.
- Dependencies: relies on `<asm/bitfield.h>` and external Octeon address helpers like `CVMX_ADD_IO_SEG`; no behavior exists here beyond register encoding.
- Integration role: this is the register contract for all CSR accesses in the Octeon driver, including initialization, FIFO sizing, interrupt decode, per-channel programming, and root-hub status extraction.
- Risks: these unions are hardware-facing and therefore brittle; any bitfield layout, endianness, or address-calculation mismatch would silently corrupt controller behavior; only the visible subset of registers is modeled here, so higher-level logic depends on these definitions being exact.
- Study notes: separate the namespace mentally into `USBC` core/host registers versus `USBN` wrapper/clock/DMA/PHY registers; the long comments are effectively the programming manual the `.c` file follows.
