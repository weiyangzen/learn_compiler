# Research: sources/bpf-next/sound/soc/codecs/cs42l43-jack.c

Source group: `group-004278-99c4d1471ba6`
Grouped report: `Docs/researches/groups/group-004278-99c4d1471ba6_research.md`

## `sources/bpf-next/sound/soc/codecs/cs42l43-jack.c`
- Dedicated CS42L43 jack/accessory-detect implementation: firmware-property parsing, headset bias control, type/load/button detection, delayed work, IRQ handlers, and a user-visible jack override control.
- Important symbols: `cs42l43_set_jack`, `cs42l43_find_index`, `cs42l43_start/stop_hs_bias`, `cs42l43_start/stop_button_detect`, `cs42l43_run_type_detect`, `cs42l43_run_load_detect`, `cs42l43_tip_sense_work`, `cs42l43_jack_put`, plus the `cs42l43_jack_override_modes` table.
- Dependencies/integration: uses `struct cs42l43_codec` from `cs42l43.h`, the MFD core regmap/register definitions, runtime PM, delayed workqueues, DAPM mutex protection during load-detect reconfiguration, and ALSA jack reporting.
- Risks/study notes: detection paths are asynchronous and stateful (`jack_lock`, completions, `jack_present`, `button_detect_running`); many low-level register writes do not check errors. The override control reprograms switch matrices directly and bypasses auto-detect, so it is a useful entry point for studying manual routing/debug behavior.
