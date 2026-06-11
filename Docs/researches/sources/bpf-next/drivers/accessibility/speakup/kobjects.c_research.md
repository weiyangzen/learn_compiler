# Research: sources/bpf-next/drivers/accessibility/speakup/kobjects.c

Source group: `group-001017-0d2a5e708d89`
Grouped report: `Docs/researches/groups/group-001017-0d2a5e708d89_research.md`

## `sources/bpf-next/drivers/accessibility/speakup/kobjects.c`
- Purpose: implements Speakup’s sysfs surface under `/sys/accessibility/speakup`, including core settings, punctuation classes, i18n message groups, keymap import/export, character descriptions, and current synth/version reporting.
- Important symbols: `chars_chartab_show/store`, `keymap_show/store`, `punc_show/store`, `spk_var_show/store` (exported for synth drivers), `message_show/store`, `speakup_kobj_init/exit`; `main_attr_group` and `i18n_attr_group` define the exposed layout.
- Dependencies: heavy use of global state from `main.c` and shared helpers from `speakup.h`/`spk_priv.h` such as `spk_characters`, `spk_chartab`, `spk_set_num_var`, `spk_set_string_var`, `spk_find_msg_group`, `synth_init`, `synth_write`; protected by `speakup_info.spinlock`.
- Integration role: this is the user/kernel control plane for runtime reconfiguration; synth-specific drivers reuse `spk_var_show/store` for their own per-synth sysfs directories.
- Risks: many store paths parse ad hoc text protocols and silently reject partial lines; `spk_var_store` calls `string_unescape_any_inplace` on a `const char *` buffer after casting away const; several operations allocate with `GFP_ATOMIC` while holding the spinlock; `silent_store`/`synth_store` use `strlen(buf)` instead of `count`.
- Study notes: “reset” semantics are encoded by leading `d/D/r/R`; keymap import validates `KEY_MAP_VER` and table bounds; i18n message groups are indexed relative to each group’s `start`.
