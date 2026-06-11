# Research: sources/bpf-next/sound/soc/codecs/rt5682-sdw.c

Source group: `group-004315-d7e489bfa9bd`
Grouped report: `Docs/researches/groups/group-004315-d7e489bfa9bd_research.md`

## `sources/bpf-next/sound/soc/codecs/rt5682-sdw.c`
Purpose: SoundWire transport/bus-facing layer for the RT5682 ASoC codec. It adapts the common codec core to an `sdw_slave`, provides an indirect regmap over SoundWire vendor registers, exposes the SoundWire DAI, and owns SoundWire-specific init, stream attachment, interrupt, and PM sequencing.

Important symbols/configuration:
- `rt5682_sdw_read` / `rt5682_sdw_write`: indirect 16-bit register access tunneled through SoundWire control registers `0x3000/0x3001/0x3004/0x3005/0x3008`.
- `rt5682_sdw_indirect_regmap`: logical codec regmap layered on top of the SoundWire regmap; reuses common tables/functions from `rt5682.c`/`rt5682.h`.
- `rt5682_sdw_hw_params` / `rt5682_sdw_hw_free`: bind ALSA substreams to SoundWire streams with `sdw_stream_add_slave` / `sdw_stream_remove_slave`; also program `RT5682_SDW_REF_CLK` and ADC/DAC OSR fields based on sample rate.
- `rt5682_dai[]`: registers three DAIs, but only `rt5682-sdw` uses `rt5682_sdw_ops`; AIF1/AIF2 reuse common ops from `rt5682.c`.
- `rt5682_io_init`: first hardware bring-up path. Verifies `RT5682_DEVICE_ID == DEVICE_ID`, runs `rt5682_calibrate`, applies patch/default analog and PLL2/SDW setup, enables jack detect, then marks `hw_init/first_hw_init`.
- `rt5682_read_prop`: advertises SoundWire topology: source port bitmap `0x4`, sink port bitmap `0x2`, simple channel prepare state machine, wake capability, parity quirk.
- `rt5682_clock_config` / `rt5682_bus_config`: derive register value from `params.curr_dr_freq >> 1` and program SDW registers `0xe0` and `0xf0`.

Dependencies/integration role:
- Depends heavily on common codec state/helpers in `struct rt5682_priv`, `rt5682_apply_patch_list`, `rt5682_calibrate`, `rt5682_get_ldo1`, `rt5682_soc_component_dev`, and the readable/volatile register filters from the core driver.
- Integrates with ALSA SoC (`snd_soc_*`), SoundWire core (`sdw_*`, `snd_sdw_params_to_config`), regmap, runtime PM, delayed work for jack detection, and Linux device-managed allocation/registration.
- Runtime PM comments show this layer intentionally delays “active” state until enumeration completes to avoid ASoC `pm_runtime_get_sync()` races.

Risks:
- `rt5682_sdw_read`/`write` ignore `regmap_*` return codes; failures silently produce stale or partial data.
- Sample-rate switch in `rt5682_sdw_hw_params` is closed over known rates; unsupported rates return `-EINVAL` after a slave may already have been added unless caller unwinds through `hw_free`.
- `rt5682_io_init` contains long ordered magic register programming with minimal symbolic explanation; fragile for bring-up/debugging.
- Suspend/resume ordering is subtle: interrupt masking, `disable_irq` flag, `unattach_request`, regcache state, and `initialization_complete` timeout all must line up.
- `rt5682_sdw_readable_register` only exposes a tiny set of direct SDW-side addresses; all codec-space access relies on the indirect regmap path.

Study notes:
- Read this together with `rt5682_probe` in the core file: component probe waits on `slave->initialization_complete`, while this file owns actual hardware enumeration init.
- The SoundWire DAI is not a standalone datapath; it feeds the common DAPM graph via `"SDWRX"`/`"SDWTX"` widgets defined in `rt5682.c`.
- `first_hw_init` means “has ever been initialized”; later attaches use regcache sync/reinit instead of full cold programming.
