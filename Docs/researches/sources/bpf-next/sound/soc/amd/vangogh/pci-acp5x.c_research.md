# Research: sources/bpf-next/sound/soc/amd/vangogh/pci-acp5x.c

Source group: `group-004265-3ed803e437e0`
Grouped report: `Docs/researches/groups/group-004265-3ed803e437e0_research.md`

## `sources/bpf-next/sound/soc/amd/vangogh/pci-acp5x.c`
- Purpose: VanGogh ACP5x PCI parent driver for the legacy path, handling ACP bring-up/teardown, config gating against SOF, and child platform-device creation.
- Important symbols/config: `snd_acp5x_probe()`, `acp5x_power_on()/reset()/init()/deinit()`, config gate using `snd_amd_acp_find_config()` plus `FLAG_AMD_LEGACY`/`FLAG_AMD_SOF`, pin-config check `I2S_MODE`, child devices `"acp5x_i2s_dma"`, `"acp5x_i2s_playcap"`, `"acp5x_mach"`.
- Dependencies/integration: uses `mach-config.h` flags to avoid binding when SOF owns the device, unless SOF support is absent in kernel config. Creates four platform devices sharing the BAR and IRQ resource for DMA/DAI/machine layers.
- Risks/study notes: child-unwind path unregisters only already-created devices (`for (--i; i >= 0; i--)`), which is cleaner than some earlier drivers. Probe is restricted to PCI revision `0x50`, and runtime/system PM simply replays ACP init/deinit around the children.
