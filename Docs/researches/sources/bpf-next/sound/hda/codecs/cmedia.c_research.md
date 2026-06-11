# Research: sources/bpf-next/sound/hda/codecs/cmedia.c

Source group: `group-004219-cffbf640362b`
Grouped report: `Docs/researches/groups/group-004219-cffbf640362b_research.md`

## `sources/bpf-next/sound/hda/codecs/cmedia.c`
Purpose: minimal generic HDA codec driver for C-Media CMI8888/CMI9880 variants.

Important symbols/configuration:
- `cmedia_probe()` allocates a plain `hda_gen_spec`, parses pin default config, runs generic auto-config, and for CMI8888 optionally adds a manual “Headphone Amp Playback Volume” control on NID `0x10`.
- `is_cmi8888` is inferred from `id->vendor_id == 0x13f68888`.
- For CMI8888, `spec->out_vol_mask = (1ULL << 0x10)` excludes the headphone-boost widget from generic output-volume selection.

Dependencies/integration:
- Entirely built on the generic HDA parser/control/PCM infrastructure.
- No custom init, suspend, or fixup logic beyond the extra control.
- Registers IDs for `0x13f68888`, `0x13f69880`, and `0x434d4980`.

Risks:
- Very little driver-specific safety net; success depends on generic parser compatibility with the codec’s pin config.
- The manual headphone control assumes pin `0x10` is a headphone output when defcfg says so.

Study notes:
- This is a good “generic HDA patch driver” baseline to contrast against the much more specialized Cirrus/Conexant files.
- The main custom logic is just excluding one widget from generic volume handling and re-exposing it explicitly.
