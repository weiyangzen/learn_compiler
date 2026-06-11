# Research: sources/bpf-next/sound/soc/codecs/lpass-macro-common.c

Source group: `group-004289-3d241dafed5a`
Grouped report: `Docs/researches/groups/group-004289-3d241dafed5a_research.md`

## `sources/bpf-next/sound/soc/codecs/lpass-macro-common.c`
- Purpose: shared helpers for Qualcomm LPASS codec macros. It centralizes power-domain attachment and a process-wide codec-version variable.
- Important symbols/configuration: `lpass_macro_pds_init()` attaches `"macro"` and `"dcodec"` PM domains and runtime-resumes them; `lpass_macro_pds_exit()` unwinds that; `lpass_macro_set_codec_version()`/`lpass_macro_get_codec_version()` guard a static `lpass_codec_version` with `lpass_codec_mutex`.
- Dependencies/integration: used by per-macro drivers such as `lpass-rx-macro.c`; depends on device-tree `power-domains`, PM domain attach helpers, and runtime PM.
- Risks/quirks visible here: codec version is global state, not device-scoped, so multiple LPASS codec instances with different versions would overwrite each other; callers also have to handle the `NULL` return from `lpass_macro_pds_init()` when no `power-domains` property exists.
- Study notes: this file is infrastructure, not audio logic. Its main impact on other drivers is deciding whether probe gets PM domains and which codec-version-specific register layout to use.
