# Research: sources/bpf-next/sound/soc/codecs/lpass-macro-common.h

Source group: `group-004289-3d241dafed5a`
Grouped report: `Docs/researches/groups/group-004289-3d241dafed5a_research.md`

## `sources/bpf-next/sound/soc/codecs/lpass-macro-common.h`
- Purpose: shared declarations for LPASS macro drivers.
- Important symbols/configuration: feature flags `LPASS_MACRO_FLAG_HAS_NPL_CLOCK` and `LPASS_MACRO_FLAG_RESET_SWR`; LPASS platform and codec-version enums; `struct lpass_macro` for attached PM-domain devices; inline helpers `lpass_macro_pds_exit_action()` and `lpass_macro_get_codec_version_string()`.
- Dependencies/integration: consumed by macro drivers to select register layouts, OF-match flags, and cleanup helpers.
- Risks/quirks visible here: `lpass_macro_get_codec_version_string()` does not handle `LPASS_CODEC_VERSION_2_9` even though the enum defines it; the header uses `BIT()` in flag macros without including `<linux/bitops.h>`, so it depends on transitive includes in users.
- Study notes: keep this header paired mentally with `lpass-macro-common.c`: the header explains what version/flag abstractions exist, while the C file shows how they are stored and applied.
