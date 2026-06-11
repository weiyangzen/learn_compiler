# Research: sources/bpf-next/drivers/accessibility/speakup/speakup.h

Source group: `group-001017-0d2a5e708d89`
Grouped report: `Docs/researches/groups/group-001017-0d2a5e708d89_research.md`

## `sources/bpf-next/drivers/accessibility/speakup/speakup.h`
- Purpose: primary public Speakup header for common constants, macros, globals, and cross-file function declarations.
- Important symbols/config: versioning (`SPEAKUP_VERSION`, `KEY_MAP_VER`), chartab bit flags (`SYNTH_OK`, `ALPHA`, `PUNC`, `B_WDLM`, etc.), convenience tests `IS_WDLM/IS_CHAR/IS_TYPE`, exported runtime globals (`synth`, `spk_characters`, `spk_chartab`, `spk_key_buf`, `spk_unprocessed_sound`), and major service APIs.
- Dependencies: `spk_types.h` and `i18n.h`.
- Integration role: contract surface tying core engine, sysfs code, fake keyboard support, selection, and synth drivers together.
- Risks: exposes many mutable globals, so layering is weak; macros assume 8-bit indexing into `spk_chartab`, which matters for non-Latin-1 handling.
- Study notes: synth drivers rely on `spk_var_show/store` plus shared global strings like `spk_str_caps_start/stop`.
