# Research: sources/bpf-next/drivers/bus/omap_l3_smx.c

Source group: `group-001079-cd48924e997c`
Grouped report: `Docs/researches/groups/group-001079-cd48924e997c_research.md`

## `sources/bpf-next/drivers/bus/omap_l3_smx.c`
- Purpose: OMAP3 L3 SMX error driver. It decodes 64-bit error/status logs from the older OMAP3 interconnect, reports initiator/error/address information, clears agent state, and BUGs on severe timeout classes.
- Important symbols: the inline decoders (`omap3_l3_decode_*()`), `omap3_l3_block_irq()`, `omap3_l3_app_irq()`, and the platform-driver probe/remove pair.
- Dependencies/integration: uses the offset/ID tables from `omap_l3_smx.h`, one MMIO resource, two IRQs, and optional OF match data for `"ti,omap3-l3-smx"`.
- Risks/study notes: `__ffs(status)` is used without an explicit zero-status guard, so spurious IRQs rely on hardware never presenting an empty status; timeout conditions call `BUG_ON`, which is a deliberate crash policy; resource management is older style (`request_irq`, `ioremap`, `kfree`) rather than devm.
