# Research: sources/bpf-next/sound/soc/codecs/wsa881x.c

Source group: `group-004350-0256d4f36cc2`
Grouped report: `Docs/researches/groups/group-004350-0256d4f36cc2_research.md`

## `sources/bpf-next/sound/soc/codecs/wsa881x.c`
- Purpose: SoundWire ASoC codec driver for the Qualcomm WSA881x speaker amp, handling register defaults, runtime PM, SoundWire ports/streams, DAPM power-up sequencing, and user controls.
- Important symbols/configuration: Large register map split into digital/analog address spaces, with `wsa881x_defaults`, readable/volatile filters, and `wsa881x_regmap_config`. `struct wsa881x_priv` tracks regmap, SoundWire stream state, GPIO shutdown polarity workaround, active/prepared/enabled ports, and init status. `wsa881x_init()` applies rev-2.0 patches and hardware bring-up writes. `wsa881x_set_port/get_port()` expose logical enable switches for DAC/COMP/BOOST/VISENSE ports. `wsa881x_hw_params()` maps enabled ports into `sdw_stream_add_slave()`. `wsa881x_spkr_pa_event()` sequences OCP, gain select, and optional VISENSE front-end/ADC control.
- Dependencies: SoundWire core/types/register helpers, regmap over SDW, runtime PM, GPIO descriptors, ASoC component/DAPM/DAI APIs.
- Integration role: Registers as `wsa881x-codec` SoundWire slave, exports one playback DAI (`SPKR` at fixed 48 kHz/16-bit/mono), and uses runtime PM plus the `powerdown` GPIO to gate hardware access.
- Risks: The shutdown GPIO includes a compatibility inversion hack; behavior depends on DT polarity conventions and warns about outdated/unsupported configurations. PA gain changes are intentionally stepped with delays and depend on runtime PM being active. Stream setup only includes ports whose software switches are enabled, so routing and DAPM state can diverge if port control is misused.
- Study notes: The critical runtime path is `probe` -> `wsa881x_update_status`/`wsa881x_init` -> `hw_params`/SoundWire port setup -> DAPM `SPKR PGA` event sequencing -> runtime suspend/resume with regcache sync.
