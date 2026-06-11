# Research: sources/bpf-next/sound/soc/codecs/mt6359-accdet.h

Source group: `group-004296-f6b098fe8918`
Grouped report: `Docs/researches/groups/group-004296-f6b098fe8918_research.md`

## `sources/bpf-next/sound/soc/codecs/mt6359-accdet.h`

- Purpose: shared types, enums, masks, and public API for the MT6359 accdet driver.
- Important symbols:
  - Jack masks:
    - `MT6359_ACCDET_JACK_MASK` combines headphone/headset/button bits.
    - `MT6359_ACCDET_BTN_MASK` isolates buttons.
  - Headset modes: `HEADSET_MODE_1`, `_2`, `_6`.
  - `enum eint_moisture_status`: plug/moisture state values such as `M_PLUG_IN`, `M_PLUG_OUT`, `M_WATER_IN`.
  - State enum for debounce programming: `accdet_state000`...`eint_inverter_state000`.
  - Threshold/config structs:
    - `struct three_key_threshold`
    - `struct four_key_threshold`
    - `struct pwm_deb_settings`
    - `struct dts_data`
  - Runtime state container `struct mt6359_accdet`: ALSA jack pointer, regmap/device, capabilities, IRQ numbers, mutex, current jack/button/status fields, calibrated voltage, and workqueue/work items.
  - Public API `mt6359_accdet_enable_jack_detect()`, with stubbed `-EOPNOTSUPP` fallback when the Kconfig option is disabled.
- Dependencies:
  - Relies on ALSA jack bit definitions and kernel types.
  - Consumed directly by `mt6359-accdet.c`; exposed API is for other codec/machine code.
- Integration role:
  - Defines the software-visible ABI for MT6359 jack detection inside the sound subsystem.
  - Encapsulates DT-derived tuning data separately from live interrupt/reporting state.
- Risks:
  - `struct dts_data` contains fields not used in the visible `.c` subset yet, so consumers must avoid assuming all fields are active.
  - Capability and status fields are plain integers/bitmasks; misuse is easy without helper wrappers.
- Study notes:
  - This header is the quickest map of the driver’s conceptual model: capabilities, thresholds, debounce tables, live state, and exported entrypoint.
  - When reading the `.c` file, use these enums to decode the meaning of `accdet_status`, `jd_sts`, and debounce selector values.
