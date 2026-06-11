# Research: sources/bpf-next/drivers/mailbox/imx-mailbox.c

Source group: `group-002071-8d879e930544`
Grouped report: `Docs/researches/groups/group-002071-8d879e930544_research.md`

## `sources/bpf-next/drivers/mailbox/imx-mailbox.c`
- Purpose and key symbols: the main NXP i.MX MU driver supporting many SoC variants through `struct imx_mu_dcfg`. It abstracts register layouts, channel types (`TX`, `RX`, `TXDB`, `RXDB`, `RST`, `TXDB_V2`), RPC framing for SCU/S4/SECO, runtime PM, and side-A/side-B differences.
- Dependencies and integration: tightly integrated with the mailbox framework, clocks, PM runtime, child-device population, and firmware-side protocols from `linux/firmware/imx/*`. Variant-specific configs select the TX/RX/doorbell implementations, xlate rules, register offsets, and IRQ topology.
- Risks and study notes: this file’s complexity is mostly in variant behavior and control-register concurrency; `imx_mu_xcr_rmw()` plus enable/disable ordering are central. SECO and S4 paths do synchronous multiword transfer with timeouts, while generic paths expose more conventional mailbox semantics; review should separate those protocol families rather than treating the file as one uniform implementation.
