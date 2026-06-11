# Research: sources/bpf-next/sound/soc/fsl/fsl_spdif.c

Source group: `group-004354-abb774fee75a`
Grouped report: `Docs/researches/groups/group-004354-abb774fee75a_research.md`

## `sources/bpf-next/sound/soc/fsl/fsl_spdif.c`
- Purpose: Freescale S/PDIF CPU-DAI driver covering playback/capture, clock derivation, IEC958 controls, interrupt handling, and runtime PM.
- Important symbols/config:
  - `struct fsl_spdif_soc_data` describes SoC differences: raw-capture support, interrupt count, root-clock sharing, bursts, supported TX formats.
  - `struct fsl_spdif_priv` holds clocks, regmap, DMA params, DPLL state, cached clock-divider solutions, channel-status/user-bit state.
  - Playback clock/rate path: `fsl_spdif_probe_txclk()`, `fsl_spdif_txclk_caldiv()`, `spdif_set_sample_rate()`, `spdif_reparent_rootclk()`.
  - Control surface: IEC958 playback/capture status, subcode/Q-subcode, V-bit, RX sample rate, bypass mode, user-sync mode, optional raw capture mode.
  - Startup/trigger/shutdown handle SCR/STC programming and interrupt/DMA enablement.
- Dependencies:
  - ALSA SoC, `regmap`, runtime PM, `bitrev`, clock framework, `imx-pcm`, local PLL helper functions in `fsl_utils`.
- Integration role:
  - Exposes one DAI with fixed stereo channels, SoC-specific rate/format masks, and many mixer controls.
  - Uses multiple IRQ lines on some SoCs and can reparent/set root clocks unless the platform marks the root clock as shared.
- Risks:
  - Clock solving logic is permissive and optimized for “best fit”, not exactness unless available; small deviation is accepted.
  - `fsl_spdif_bypass_put()` directly mutates PCM `substream_count`, which is effective but subtle state manipulation.
  - Several interrupt handlers only log conditions; comments mark some clear/recovery paths as FIXME.
  - Raw capture mode mutates `cpu_dai->driver->capture.formats` at runtime.
- Study notes:
  - The driver treats received channel/user/Q data as a sideband control plane, not just PCM transport.
  - For sample-rate understanding, follow `spdif_set_sample_rate()` into `STC_*` fields from `fsl_spdif.h`.
