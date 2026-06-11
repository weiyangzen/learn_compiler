# Research: sources/bpf-next/drivers/char/ipmi/kcs_bmc_npcm7xx.c

Source group: `group-001086-67a273889ad8`
Grouped report: `Docs/researches/groups/group-001086-67a273889ad8_research.md`

## `sources/bpf-next/drivers/char/ipmi/kcs_bmc_npcm7xx.c`
- Purpose: Nuvoton NPCM7xx KCS BMC hardware backend.
- Important symbols: `struct npcm7xx_kcs_reg` maps per-channel register offsets; `struct npcm7xx_kcs_bmc` adds a parent `regmap` and selected register table entry.
- Core logic: per-channel `io_inputb/io_outputb/io_updateb` wrappers use regmap; `npcm7xx_kcs_irq_mask_update()` toggles OBE/IBF interrupt enables; `npcm7xx_kcs_enable_channel()` controls host and local IRQ enable bits; `npcm7xx_kcs_probe()` reads DT property `kcs_chan`, configures IRQ, enables the channel, and registers with the KCS core.
- Dependencies/integration: platform driver bound by `"nuvoton,npcm750-kcs-bmc"`; integrates upward identically to the Aspeed backend.
- Risks/study notes: channel selection is purely DT-driven; there is no dynamic register-offset detection. Unlike Aspeed, OBE IRQ support appears native.
