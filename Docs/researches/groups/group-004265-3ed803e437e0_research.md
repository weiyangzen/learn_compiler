## `sources/bpf-next/sound/soc/amd/ps/pci-ps.c`
- Purpose: top-level PCI driver for AMD Pink Sardine ACP6.3/7.0/7.1/7.2 audio, responsible for MMIO bring-up, IRQ dispatch, ACPI-based device discovery, child platform-device creation, SoundWire manager hookup, and machine-driver registration.
- Important symbols/config: `snd_acp63_probe()`, `snd_acp63_remove()`, `acp63_irq_handler()`, `check_and_handle_sdw_dma_irq()`, `get_acp63_device_config()`, `create_acp63_platform_devs()`, `acp63_machine_register()`, PCI rev gates `ACP63_PCI_REV`..`ACP72_PCI_REV`, optional `CONFIG_SND_SOC_AMD_SOUNDWIRE`.
- Dependencies/integration: relies on `acp63.h` types/constants, `ps-common.c` via `acp63_hw_init_ops()`/`acp70_hw_init_ops()`, ACPI helpers, `sdw_amd_*` SoundWire core, ALSA period callbacks, and machine tables from `mach-config.h`. It instantiates `"acp_ps_pdm_dma"`, `"dmic-codec"`, `"amd_ps_sdw_dma"`, and the machine device.
- Risks/study notes: IRQ flow is split between hard IRQ and threaded IRQ, with DMA interrupts latched into per-stream arrays before `IRQ_WAKE_THREAD`; review stream-index mappings carefully because ACP63 and ACP70+ use different register/stream layouts. Cleanup paths are nontrivial and worth tracing for partial-probe failures, especially mixed PDM+SDW cases.

## `sources/bpf-next/sound/soc/amd/ps/ps-common.c`
- Purpose: shared ACP hardware ops for Pink Sardine families, covering power/reset/interrupt sequencing, pin-config decoding, suspend/resume, SoundWire wake handling, and deferred DMA period notification.
- Important symbols/config: `acp63_*` and `acp70_*` init/deinit helpers, `acp63_get_config()` vs `acp70_get_config()`, `snd_acp63_suspend()/resume()`, `snd_acp70_suspend()/resume()`, and exported initializers `acp63_hw_init_ops()` / `acp70_hw_init_ops()`.
- Dependencies/integration: fills `struct acp_hw_ops` consumed by the PCI driver; uses `acp63_dev_data` state fields like `sdw_en_stat`, saved pad-keeper/pulldown registers, and per-stream interrupt-status arrays that are consumed by the SDW DMA platform device.
- Risks/study notes: suspend logic has a special “leave ACP partially alive if SDW is enabled” path via `ACP_ZSC_DSP_CTRL`; that is central to wake/PME behavior. `handle_acp63_sdw_pme_event()` assumes `adata->sdw`/`pdev[]` are valid when wake-enable bits are set.

## `sources/bpf-next/sound/soc/amd/ps/ps-mach.c`
- Purpose: minimal ALSA machine driver for Pink Sardine DMIC-only configurations.
- Important symbols/config: single DAI link `acp63_dai_pdm[]`, card `acp63_card`, CPU/platform component `"acp_ps_pdm_dma.0"`, codec `"dmic-codec.0"`/`"dmic-hifi"`, probe `acp63_probe()`.
- Dependencies/integration: registered only when the PCI driver decides PDM is present without SoundWire; depends on the PDM DMA platform device and generic `dmic-codec`.
- Risks/study notes: `struct acp63_pdm *machine = NULL;` is stored as card drvdata but unused here; this file is intentionally thin, so most behavior lives in the DMA driver and generic codec.

## `sources/bpf-next/sound/soc/amd/ps/ps-pdm-dma.c`
- Purpose: PDM capture DMA engine for Pink Sardine ACP6.3/7.x, exposing an ALSA CPU DAI/component and managing ACP WOV/PDM hardware.
- Important symbols/config: module param `pdm_gain`, hardware caps `acp63_pdm_hardware_capture`, DMA setup `acp63_config_dma()`, ring-buffer init `acp63_init_pdm_ring_buffer()`, trigger `acp63_pdm_dai_trigger()`, PM hooks `acp63_pdm_resume()/suspend()`.
- Dependencies/integration: child platform device `"acp_ps_pdm_dma"` from the PCI driver, generic DMIC machine driver, MMIO/register constants from `acp63.h`, shared `acp_lock` from the parent `acp63_dev_data`.
- Risks/study notes: capture-only path, fixed 48 kHz stereo `S32_LE`. Interrupt enable/disable is mutex-protected because the shared interrupt-control register is also touched by other ACP blocks. Resume restores DMA page tables and ring-buffer programming from `runtime->private_data`, so stale stream state would matter.

## `sources/bpf-next/sound/soc/amd/ps/ps-sdw-dma.c`
- Purpose: SoundWire DMA backend for Pink Sardine, translating ALSA substreams into ACP SDW ring-buffer, FIFO, IRQ-mask, and enable-register programming for ACP63 and ACP70+ layouts.
- Important symbols/config: per-revision register tables `acp63_sdw*_dma_reg[]` / `acp70_sdw*_dma_reg[]`, enable-register arrays, `acp63_sdw_dma_hw_params()`, `acp63_sdw_dma_enable()`, `acp63_restore_sdw_dma_config()` / `acp70_restore_sdw_dma_config()`.
- Dependencies/integration: platform device `"amd_ps_sdw_dma"` from the PCI driver; ALSA CPU DAI identity comes from SoundWire manager DAIs (`cpu_dai->id`, `snd_soc_dai_get_drvdata()` -> `amd_sdw_manager`). Parent IRQ code in `pci-ps.c` sets per-stream interrupt bits that `ps-common.c` converts into `snd_pcm_period_elapsed()`.
- Risks/study notes: the file encodes two distinct ABI maps: ACP63 SDW1 only has one TX/one RX stream, whereas ACP70+ SDW1 has six logical stream slots. Resume correctness depends on restoring both page tables and watermark/interrupt state for every still-open substream.

## `sources/bpf-next/sound/soc/amd/raven/Makefile`
- Purpose: Kbuild manifest for Raven Ridge ACP3x legacy audio pieces.
- Important symbols/config: builds `snd-pci-acp3x`, `snd-acp3x-pcm-dma`, `snd-acp3x-i2s` under `CONFIG_SND_SOC_AMD_ACP3x`.
- Dependencies/integration: no machine driver here; platform devices created by the PCI driver bind to the two child modules.
- Risks/study notes: module split mirrors parent PCI + PCM DMA + CPU DAI structure seen in later AMD ACP drivers.

## `sources/bpf-next/sound/soc/amd/raven/acp3x-i2s.c`
- Purpose: CPU DAI driver for Raven ACP3x I2S/TDM interfaces, configuring sample format, TDM framing, and stream enable bits for SP/BT instances.
- Important symbols/config: `acp3x_i2s_set_fmt()`, `acp3x_i2s_set_tdm_slot()`, `acp3x_i2s_hwparams()`, `acp3x_i2s_trigger()`, DAI caps up to 8 playback channels and 2 capture channels.
- Dependencies/integration: depends on `struct i2s_dev_data` from `acp3x.h`, register offsets from `chip_offset_byte.h`, and platform info from the machine/card drvdata to choose `play_i2s_instance` or `cap_i2s_instance`.
- Risks/study notes: the resource passed to this platform device is the TDM MMIO slice, but access helpers subtract `ACP3x_PHY_BASE_ADDRESS`, so callers pass absolute offsets in “fake virtual” form. TDM and non-TDM share registers with mode bits toggled dynamically.

## `sources/bpf-next/sound/soc/amd/raven/acp3x-pcm-dma.c`
- Purpose: Raven ACP3x PCM DMA engine, IRQ handler, page-table/ring-buffer programming, ALSA component implementation, and PM restore.
- Important symbols/config: `i2s_irq_handler()`, `config_acp3x_dma()`, `acp3x_dma_open()/hw_params()/pointer()/close()`, `acp3x_resume()`, hardware capability tables for playback/capture.
- Dependencies/integration: platform device `"acp3x_rv_i2s_dma"` from the PCI driver; interacts with CPU DAI and machine-card `acp3x_platform_info` to decide BT vs SP stream routing; uses `acp_get_byte_count()` from `acp3x.h`.
- Risks/study notes: `acp3x_dma_close()` clears substream pointers but does not `kfree()` `runtime->private_data`, unlike newer drivers. `acp3x_resume()` only restores one playback and one capture stream, using `play_stream`/`capture_stream`; SP-side second stream pointers are handled separately but only one set of `reg_val/frmt_val` survives each branch.

## `sources/bpf-next/sound/soc/amd/raven/acp3x.h`
- Purpose: Raven ACP3x local ABI header with constants, stream/device structs, MMIO helpers, and byte-counter helper.
- Important symbols/config: instance IDs `I2S_SP_INSTANCE`/`I2S_BT_INSTANCE`, buffer/period limits, FIFO/memory-window offsets, `struct i2s_dev_data`, `struct i2s_stream_instance`, `rv_readl()/rv_writel()`, `acp_get_byte_count()`.
- Dependencies/integration: includes exhaustive register-offset header `chip_offset_byte.h`; all Raven source files depend on this contract for shared state layout and register access.
- Risks/study notes: `acp_get_byte_count()` ORs high and low 32-bit values rather than shifting high before combine; if the hardware exposes real 64-bit counters, that deserves scrutiny. Access helpers assume callers pass absolute register addresses plus remapped BAR base.

## `sources/bpf-next/sound/soc/amd/raven/chip_offset_byte.h`
- Purpose: generated-style register map for ACP3.0 blocks, defining absolute byte offsets for DMA, AXI2AXI ATU, clock/reset, interrupt, SoundWire, audio buffers, TDM, Azalia, and scratch registers.
- Important symbols/config: `mmACP_*` namespace, especially `mmACP_EXTERNAL_INTR_*`, `mmACP_*_RINGBUF*`, `mmACP_I2STDM_*`, `mmACP_BTTDM_*`, `mmACP_SCRATCH_REG_*`.
- Dependencies/integration: forms the low-level ABI consumed by all Raven driver code through `acp3x.h`.
- Risks/study notes: there is no logic here, but the rest of the stack depends on these values exactly; this is the key source when checking whether DMA setup or IRQ routing uses the correct hardware register.

## `sources/bpf-next/sound/soc/amd/raven/pci-acp3x.c`
- Purpose: top-level Raven ACP3x PCI driver that powers/resets hardware, checks pin config, and instantiates child platform devices for DMA and I2S DAIs.
- Important symbols/config: `snd_acp3x_probe()`, `acp3x_power_on()/reset()/init()/deinit()`, `ACP3x_DEVS`, pin-config gate `I2S_MODE`, child names `"acp3x_rv_i2s_dma"` and `"acp3x_i2s_playcap"`.
- Dependencies/integration: uses `acp3x.h` helpers/constants, creates four platform devices sharing BAR resources, stores PME state to restore after power-on, and enables runtime PM.
- Risks/study notes: child `pdevinfo[1]` and `[2]` both point at `res[1]` (`acp3x_i2s_sp`), while `[3]` points at `res[2]` (`acp3x_i2s_bt`); manifest suggests three DAI instances but only two MMIO resource slices, so instance/resource mapping is worth checking. Probe only accepts PCI revision `0x00`.

## `sources/bpf-next/sound/soc/amd/renoir/Makefile`
- Purpose: Kbuild manifest for Renoir ACP3x/PDM-only path.
- Important symbols/config: builds `snd-rn-pci-acp3x`, `snd-acp3x-pdm-dma`, and machine driver `snd-acp3x-rn`; machine module is gated separately by `CONFIG_SND_SOC_AMD_RENOIR_MACH`.
- Dependencies/integration: expresses a smaller stack than Raven/Vangogh: PCI parent + PDM DMA + simple machine.
- Risks/study notes: split config means the PCI/PDM pieces can exist without the machine module.

## `sources/bpf-next/sound/soc/amd/renoir/acp3x-pdm-dma.c`
- Purpose: Renoir ACP3x PDM capture driver, including its own IRQ handler and ALSA component/DAI implementation.
- Important symbols/config: module param `pdm_gain`, `pdm_irq_handler()`, `init_pdm_ring_buffer()`, `enable_pdm_clock()`, `config_acp_dma()`, `acp_pdm_dai_trigger()`, PM restore hooks.
- Dependencies/integration: platform device `"acp_rn_pdm_dma"` created by `rn-pci-acp3x.c`, constants/types from `rn_acp3x.h`, generic `dmic-codec`, simple Renoir machine driver.
- Risks/study notes: `disable_pdm_interrupts()` uses `ext_int_ctrl |= ~PDM_DMA_INTR_MASK` instead of clearing the bitmask, which looks suspicious because it can set unrelated bits. Format table exposes `S24_LE|S32_LE` at DAI level, but runtime hw caps are `S32_LE` only.

## `sources/bpf-next/sound/soc/amd/renoir/acp3x-rn.c`
- Purpose: tiny Renoir machine driver for DMIC capture.
- Important symbols/config: single DAI link `acp_dai_pdm[]`, card `acp_card`, CPU/platform `"acp_rn_pdm_dma.0"`, codec `"dmic-codec.0"`.
- Dependencies/integration: binds the PDM DMA component to the generic DMIC codec after the PCI driver creates child devices.
- Risks/study notes: like the Pink Sardine DMIC machine, all substantive hardware behavior lives outside this file.

## `sources/bpf-next/sound/soc/amd/renoir/rn-pci-acp3x.c`
- Purpose: Renoir ACP PCI parent driver, handling hardware init/deinit, DMIC presence policy, DMI quirks, MSI enablement, and child platform-device creation.
- Important symbols/config: module params `acp_power_gating` and `dmic_acpi_check`, `rn_acp_init()/deinit()`, DMI quirk table `rn_acp_quirk_table`, probe `snd_rn_acp_probe()`, child names `"acp_rn_pdm_dma"`, `"dmic-codec"`, `"acp_pdm_mach"`.
- Dependencies/integration: uses `snd_amd_acp_find_config()`, ACPI `_WOV` to detect DMIC, and DMI overrides to suppress device creation on listed Lenovo systems. Runtime/system PM delegates to ACP init/deinit.
- Risks/study notes: probe fails entirely when DMIC is absent; unlike Pink Sardine, there is no mixed-device fallback. MSI is optional and disabled on unwind/remove. The DMI override path intentionally treats matching systems as “mic not present” even if ACPI reports `_WOV`.

## `sources/bpf-next/sound/soc/amd/renoir/rn_acp3x.h`
- Purpose: Renoir local ABI header for PDM-focused ACP3.1 support.
- Important symbols/config: device IDs, power/reset/status masks, PDM constants (`PDM_DMA_STAT`, `PDM_DMA_INTR_MASK`, `ACP_WOV_GAIN_CONTROL`, `ACP_COUNTER`), `struct pdm_dev_data`, `struct pdm_stream_instance`, `rn_readl()/rn_writel()`.
- Dependencies/integration: included by all Renoir source files; also declares external `snd_amd_acp_find_config()`.
- Risks/study notes: like Raven/Vangogh, MMIO helpers subtract a physical base constant, so address arithmetic in callers must stay consistent with absolute register defines.

## `sources/bpf-next/sound/soc/amd/renoir/rn_chip_offset_byte.h`
- Purpose: ACP3.1 register map header for Renoir, covering core ACP blocks and WOV/PDM registers.
- Important symbols/config: `ACP_*` offset namespace, especially `ACP_EXTERNAL_INTR_*`, `ACP_WOV_*`, `ACP_CLKMUX_SEL`, `ACP_SCRATCH_REG_*`, `ACPAXI2AXI_ATU_*`.
- Dependencies/integration: the low-level hardware ABI consumed by the Renoir PDM and PCI drivers.
- Risks/study notes: this header omits logic but is the definitive source for validating bit/register selections in the PDM driver.

## `sources/bpf-next/sound/soc/amd/vangogh/Makefile`
- Purpose: Kbuild manifest for VanGogh ACP5x legacy audio support.
- Important symbols/config: builds PCI parent, I2S CPU DAI, PCM DMA, and machine driver; machine is gated by `CONFIG_SND_SOC_AMD_VANGOGH_MACH`.
- Dependencies/integration: shows the same parent/DMA/DAI/machine layering used elsewhere.
- Risks/study notes: useful for scoping which objects participate in the non-SOF VanGogh path.

## `sources/bpf-next/sound/soc/amd/vangogh/acp5x-i2s.c`
- Purpose: ACP5x CPU DAI driver for SP and HS I2S/TDM links, with added master-clock generation support.
- Important symbols/config: `acp5x_i2s_set_fmt()` toggles TDM and `master_mode`; `acp5x_i2s_hwparams()` computes sample resolution and, in master mode, `bclk_div`/`lrclk_div`; `acp5x_i2s_trigger()` optionally calls `acp5x_set_i2s_clk()`.
- Dependencies/integration: uses shared `acp5x.h` types/helpers; machine driver sets `play_i2s_instance`/`cap_i2s_instance` so codec-specific front ends land on SP vs HS interface.
- Risks/study notes: master-clock divisor tables only cover `S16_LE` and `S32_LE`; other advertised playback formats (`S8`, `U8`) may fail in master mode. The clock-provider mode switch does not reject unsupported values.

## `sources/bpf-next/sound/soc/amd/vangogh/acp5x-mach.c`
- Purpose: board/machine driver for VanGogh handheld designs, selecting one of two codec topologies: `NAU8821 + CS35L41` or `NAU8821 + MAX98388`.
- Important symbols/config: DMI-based card selection via `acp5x_vg_quirk_table`, headphone jack setup `acp5x_8821_init()`, rate/channel/sample-bits constraints, codec-specific hw_params ops, DAPM widgets/routes, codec conf prefixes for left/right speakers.
- Dependencies/integration: binds `"acp5x_i2s_playcap.*"` CPU DAIs and `"acp5x_i2s_dma.0"` platform to external codecs `nau8821`, `cs35l41`, `max98388`. Uses `acp5x_platform_info` to route headset vs speaker traffic onto SP vs HS ACP interfaces.
- Risks/study notes: only DMI-matched Valve boards probe. The file encodes board policy more than hardware control; tracing startup ops is the main way to see how stream routing is chosen.

## `sources/bpf-next/sound/soc/amd/vangogh/acp5x-pcm-dma.c`
- Purpose: ACP5x PCM DMA/IRQ backend for VanGogh SP and HS I2S interfaces, with ALSA component implementation and suspend/resume reprogramming.
- Important symbols/config: `i2s_irq_handler()`, `config_acp5x_dma()`, `acp5x_dma_open()/hw_params()/pointer()/close()`, `acp5x_pcm_resume()`, playback/capture capability tables.
- Dependencies/integration: platform device `"acp5x_i2s_dma"` from the PCI driver; CPU DAI and machine driver choose `I2S_SP_INSTANCE` vs `I2S_HS_INSTANCE`; shared state lives in `struct i2s_dev_data`.
- Risks/study notes: resume path separately restores HS and SP playback/capture streams, plus TDM format bits, then reenables interrupts. Like Raven, the driver uses a shared IRQ and substream pointer bookkeeping rather than per-stream interrupt objects.

## `sources/bpf-next/sound/soc/amd/vangogh/acp5x.h`
- Purpose: shared VanGogh ACP5x ABI header with register-access helpers, stream/device structs, clock-generation bitfield layout, and constant tables.
- Important symbols/config: instance IDs `I2S_SP_INSTANCE`/`I2S_HS_INSTANCE`, period/buffer limits, PTE offsets, `struct i2s_dev_data`, `struct i2s_stream_instance`, `union acp_i2stdm_mstrclkgen`, `acp_get_byte_count()`, `acp5x_set_i2s_clk()`.
- Dependencies/integration: included by all ACP5x legacy driver files; wraps `vg_chip_offset_byte.h`.
- Risks/study notes: `acp5x_set_i2s_clk()` programs a packed bitfield union, so ABI correctness depends on bit ordering matching compiler/kernel expectations for this target. `acp_get_byte_count()` correctly assembles high/low halves through the union.

## `sources/bpf-next/sound/soc/amd/vangogh/pci-acp5x.c`
- Purpose: VanGogh ACP5x PCI parent driver for the legacy path, handling ACP bring-up/teardown, config gating against SOF, and child platform-device creation.
- Important symbols/config: `snd_acp5x_probe()`, `acp5x_power_on()/reset()/init()/deinit()`, config gate using `snd_amd_acp_find_config()` plus `FLAG_AMD_LEGACY`/`FLAG_AMD_SOF`, pin-config check `I2S_MODE`, child devices `"acp5x_i2s_dma"`, `"acp5x_i2s_playcap"`, `"acp5x_mach"`.
- Dependencies/integration: uses `mach-config.h` flags to avoid binding when SOF owns the device, unless SOF support is absent in kernel config. Creates four platform devices sharing the BAR and IRQ resource for DMA/DAI/machine layers.
- Risks/study notes: child-unwind path unregisters only already-created devices (`for (--i; i >= 0; i--)`), which is cleaner than some earlier drivers. Probe is restricted to PCI revision `0x50`, and runtime/system PM simply replays ACP init/deinit around the children.
