# Research: sources/bpf-next/drivers/usb/gadget/udc/aspeed-vhub/core.c

Source group: `group-003421-772ad4e913cd`
Grouped report: `Docs/researches/groups/group-003421-772ad4e913cd_research.md`

## `sources/bpf-next/drivers/usb/gadget/udc/aspeed-vhub/core.c`
- Purpose: top-level Aspeed vHub controller support, including IRQ dispatch, hardware init/reset, DMA buffer allocation for EP0s, and platform-driver probe/remove.
- Important symbols/config: `ast_vhub_done()`/`ast_vhub_nuke()` manage request completion/cancellation; `ast_vhub_irq()` demuxes top-level IRQs to generic EPs, per-port device IRQs, hub EP0, and bus events; `ast_vhub_init_hw()` programs controller-wide registers; `ast_vhub_probe()` reads DT properties for port/endpoint counts and DMA mask selection.
- Dependencies/integration: depends on helpers from `vhub.h` and sibling modules (`ast_vhub_epn_ack_irq`, `ast_vhub_dev_irq`, `ast_vhub_ep0_handle_*`, `ast_vhub_init_dev`, `ast_vhub_init_hub`); registers as a `platform_driver` matched by DT compatibles.
- Risks: IRQ handler assumes `ep0_bufs` presence and uses a single controller lock for broad dispatch; hardware init directly toggles PHY/reset/descriptor-ring mode and per-port reset bits; partial probe failure falls back to `ast_vhub_remove()`, so cleanup correctness is central.
- Study notes: start here for controller shape, DT properties (`aspeed,vhub-downstream-ports`, `aspeed,vhub-generic-endpoints`), and top-level bus-event flow.
