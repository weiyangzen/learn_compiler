# Research: sources/bpf-next/sound/soc/codecs/cs42l42-sdw.c

Source group: `group-004278-99c4d1471ba6`
Grouped report: `Docs/researches/groups/group-004278-99c4d1471ba6_research.md`

## `sources/bpf-next/sound/soc/codecs/cs42l42-sdw.c`
- SoundWire transport layer for CS42L42: defines the SoundWire DAI, port map, bus callbacks, PM hooks, and probe/remove flow around the shared `cs42l42` core.
- Key symbols: `cs42l42_sdw_dai_ops`, `cs42l42_sdw_read/_write` for regmap-over-SoundWire with delayed-read handling, `cs42l42_sdw_update_status` for ATTACH/UNATTACH sequencing, `cs42l42_sdw_bus_config` for `sclk` tracking, and `cs42l42_sdw_probe` which clones the shared regmap/component configs and switches regmap to 16-bit addresses with `CS42L42_SDW_ADDR_OFFSET`.
- Dependencies/integration: relies heavily on `cs42l42.c` exports (`cs42l42_init`, `cs42l42_common_probe`, `cs42l42_pll_config`, `cs42l42_src_config`, suspend/resume helpers) and Linux SoundWire helpers such as `sdw_stream_add_slave`, `snd_sdw_params_to_config`, `read_poll_timeout`.
- Risks/study notes: many `regmap_*` writes ignore return codes; `cs42l42_sdw_handle_unattach()` only returns `0`/`<0`, so the `ret > 0` debounce branch in runtime resume is currently unreachable from visible code; SoundWire stale-attach handling depends on reset GPIO plus `sdw_waiting_first_unattach`, which is the critical path to understand for enumeration bugs.
