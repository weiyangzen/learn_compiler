# Research: sources/bpf-next/sound/soc/fsl/fsl_xcvr.c

Source group: `group-004354-abb774fee75a`
Grouped report: `Docs/researches/groups/group-004354-abb774fee75a_research.md`

## `sources/bpf-next/sound/soc/fsl/fsl_xcvr.c`
- Purpose: NXP Audio Transceiver driver for SPDIF/ARC/eARC modes, including firmware-backed datapath management, PHY/PLL indirect access, DMA transport, channel-status controls, and runtime PM.
- Important symbols/config:
  - `struct fsl_xcvr_soc_data` distinguishes firmware name, SPDIF-only mode, EDMA usage, PHY presence, PLL programming version.
  - `struct fsl_xcvr` stores regmaps for core/PHY/PLL, clocks, reset, DMA params, mode state, channel-status buffers, capability data structure, and a reset work item.
  - Mixer/control plane:
    - mode selection: `XCVR Mode`
    - ARC electrical mode: `ARC Mode`
    - eARC capability bytes: `Capabilities Data Structure`
    - timestamp controls and IEC958 TX/RX status controls
  - PHY/PLL indirect I/O: `fsl_xcvr_ai_read/write()` plus synthetic regmaps `regmap_phy` and `regmap_pll`.
  - Transport lifecycle: `fsl_xcvr_prepare()`, `startup()`, `shutdown()`, `trigger()`.
  - Firmware path: `fsl_xcvr_load_firmware()` loads an M0+ image into paged RAM and seeds eARC capability data.
- Dependencies:
  - ALSA SoC/dmaengine PCM, `regmap`, runtime PM, firmware loader, reset framework, clocks, `bitrev`, local PLL/rate helpers from `fsl_utils`.
- Integration role:
  - Registers one DAI and one component, optionally firmware-assisted for eARC/ARC.
  - On SPDIF-only SoCs, playback support and rate constraints are narrower; on firmware-capable SoCs, mode switching dynamically changes available controls and playback stream availability.
- Risks:
  - Concurrency is nontrivial: `spinlock_t lock` protects trigger/reset sequences, and `reset_rx_work` asynchronously resets RX on preamble-related errors.
  - Runtime PM must synchronize three regmaps plus firmware reload; failures can leave the device partially initialized.
  - Mode changes mutate control writability and PCM substream counts at runtime.
  - Firmware paging/RAM offsets are hard-coded and tightly coupled to `FSL_XCVR_*` constants and the shipped firmware image format.
- Study notes:
  - The driver mixes two architectures: direct-register SPDIF status handling and firmware-backed eARC/ARC datapath management.
  - To understand clocking, read `fsl_xcvr_en_aud_pll()` and `fsl_xcvr_en_phy_pll()` together with the SoC data tables and `use_phy/spdif_only` branches.
