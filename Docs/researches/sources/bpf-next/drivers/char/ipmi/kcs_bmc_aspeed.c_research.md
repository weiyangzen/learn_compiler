# Research: sources/bpf-next/drivers/char/ipmi/kcs_bmc_aspeed.c

Source group: `group-001086-67a273889ad8`
Grouped report: `Docs/researches/groups/group-001086-67a273889ad8_research.md`

## `sources/bpf-next/drivers/char/ipmi/kcs_bmc_aspeed.c`
- Purpose: Aspeed LPC-based KCS BMC hardware backend.
- Important symbols/config: large register map for AST24xx/25xx/26xx LPC blocks; `struct aspeed_kcs_bmc` adds a `regmap`, optional upstream SerIRQ configuration, and an OBE polling timer because some hardware lacks OBE interrupts.
- Core logic: `aspeed_kcs_set_address()` programs LPC I/O decode differently per KCS channel; `aspeed_kcs_config_upstream_irq()` maps DT interrupt type/ID into SerIRQ configuration; `aspeed_kcs_irq_mask_update()` enables IBF IRQs and emulates OBE notifications via polling; `aspeed_kcs_enable_channel()` toggles channel enable bits.
- Probe flow: determines channel from DT register offsets, reads `aspeed,lpc-io-reg` and optional `aspeed,lpc-interrupts`, gets parent syscon regmap, configures addresses and IRQs, enables the channel, then registers the KCS device with `kcs_bmc_add_device()`.
- Dependencies/integration: platform driver matched by DT compatibles; integrates upward through the generic KCS core.
- Risks/study notes: channel 3 forbids explicit status-address configuration. OBE handling is partly synthetic and timer-based, so client code must tolerate races around OBF clearing.
