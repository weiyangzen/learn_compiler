# Research: sources/bpf-next/sound/soc/amd/raven/pci-acp3x.c

Source group: `group-004265-3ed803e437e0`
Grouped report: `Docs/researches/groups/group-004265-3ed803e437e0_research.md`

## `sources/bpf-next/sound/soc/amd/raven/pci-acp3x.c`
- Purpose: top-level Raven ACP3x PCI driver that powers/resets hardware, checks pin config, and instantiates child platform devices for DMA and I2S DAIs.
- Important symbols/config: `snd_acp3x_probe()`, `acp3x_power_on()/reset()/init()/deinit()`, `ACP3x_DEVS`, pin-config gate `I2S_MODE`, child names `"acp3x_rv_i2s_dma"` and `"acp3x_i2s_playcap"`.
- Dependencies/integration: uses `acp3x.h` helpers/constants, creates four platform devices sharing BAR resources, stores PME state to restore after power-on, and enables runtime PM.
- Risks/study notes: child `pdevinfo[1]` and `[2]` both point at `res[1]` (`acp3x_i2s_sp`), while `[3]` points at `res[2]` (`acp3x_i2s_bt`); manifest suggests three DAI instances but only two MMIO resource slices, so instance/resource mapping is worth checking. Probe only accepts PCI revision `0x00`.
