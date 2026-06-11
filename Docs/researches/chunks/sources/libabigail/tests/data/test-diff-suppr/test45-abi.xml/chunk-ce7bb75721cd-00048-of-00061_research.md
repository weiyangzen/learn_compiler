## `sources/libabigail/tests/data/test-diff-suppr/test45-abi.xml`

This chunk is part of a large libabigail ABI XML corpus used by `test-diff-suppr`. It records DWARF-derived ABI metadata for Linux ALSA SoC/audio-related kernel code, including type layouts, enum values, pointer typedefs, function pointer signatures, exported globals, and exported function declarations.

Important visible ABI areas:

- ASoC core/card/runtime types: `snd_soc_card`, `snd_soc_component`, `snd_soc_component_driver`, `snd_soc_pcm_runtime`, `snd_soc_dai_link`, `snd_soc_dai`, `snd_soc_dai_driver`, `snd_soc_ops`, `snd_soc_compr_ops`.
- DAPM graph and power-management types: `snd_soc_dapm_context`, `snd_soc_dapm_widget`, `snd_soc_dapm_route`, `snd_soc_dapm_update`, `snd_soc_dapm_stats`, `snd_soc_bias_level`, `snd_soc_dapm_type`.
- Topology ABI/uapi types: `snd_soc_tplg_hdr`, `snd_soc_tplg_manifest`, `snd_soc_tplg_pcm`, `snd_soc_tplg_link_config`, `snd_soc_tplg_hw_config`, `snd_soc_tplg_ctl_hdr`, vendor/private topology arrays and unions.
- Compressed audio ABI/uapi types: `snd_compr_stream`, `snd_compr_ops`, `snd_compr_params`, `snd_codec`, `snd_codec_options`, `snd_compr_caps`, `snd_compr_codec_caps`.
- Jack/GPIO support types: `snd_soc_jack`, `snd_soc_jack_pin`, `snd_soc_jack_zone`, `snd_soc_jack_gpio`.

The XML preserves exact ABI-sensitive layout details: `size-in-bits`, member `layout-offset-in-bits`, bitfield packing offsets, anonymous union/class records, pointer widths, enum integer values, source file paths, and source line/column references. These details are the core test input for ABI comparison and suppression behavior.

Visible exported symbols include ASoC core APIs such as `snd_soc_register_card`, `snd_soc_unregister_card`, `snd_soc_register_component`, `snd_soc_unregister_component`, `snd_soc_register_dai`, `snd_soc_lookup_component`, DAI helpers like `snd_soc_dai_set_sysclk`, `snd_soc_dai_set_fmt`, `snd_soc_dai_set_tdm_slot`, DAPM APIs like `snd_soc_dapm_sync`, `snd_soc_dapm_add_routes`, `snd_soc_dapm_new_controls`, jack APIs like `snd_soc_card_jack_new`, `snd_soc_jack_report`, and PCM/DPCM helpers like `snd_soc_set_runtime_hwparams` and `snd_soc_dpcm_be_set_state`.

Dependencies are represented structurally rather than as includes: types reference each other by `type-id`, with many pointers linking ASoC objects together, for example runtime to card/link/DAIs, component to card/DAPM/driver/regmap, DAPM widget to routes/kcontrols/topology objects, and compressed stream/runtime structs to codec and uapi structs.

Integration role: this file is not executable code; it is a fixture for libabigail’s ABI diff machinery. The chunk models a Linux kernel ABI surface so tests can verify detection or suppression of changes across exported symbols, public structs, function signatures, and uapi-visible layout.

Risks and study notes:

- Any manual edit is fragile: changing a `type-id`, offset, size, enum value, or function parameter can alter test meaning.
- Anonymous unions and bitfields are ABI-sensitive here; repeated small offsets like `31`, `30`, etc. represent packed bitfields, not ordinary byte offsets.
- Source paths point into kernel headers and `sound/soc/*.c`, but the XML is the authoritative visible artifact in this chunk.
- For studying this fixture, trace from exported functions to parameter `type-id`s, then into class declarations to understand what ABI surface a suppression rule might affect.
