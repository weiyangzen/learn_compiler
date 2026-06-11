# Research: sources/bpf-next/drivers/accessibility/speakup/keyhelp.c

Source group: `group-001016-6d8136069d74`
Grouped report: `Docs/researches/groups/group-001016-6d8136069d74_research.md`

## `sources/bpf-next/drivers/accessibility/speakup/keyhelp.c`
- Implements Speakup’s interactive help/key-description mode, translating functions to bound keys and vice versa.
- Key structures are `funcvals[]` mapping internal command codes to `MSG_FUNCNAME_*`, `key_offsets`/`key_data` built from `spk_our_keys`, and `spk_handle_help()` which enters help mode on `KT_SPKUP` + `SPEAKUP_HELP`, navigates by letters/cursor keys, and speaks bindings through `synth_printf()`.
- Dependencies are strong but local to Speakup internals: generated keymap state (`spk_our_keys`, `SHIFT_TBL_SIZE`), message catalogs, and synth output. Risks are fixed array sizes (`MAXFUNCS`, `MAXKEYS`), hidden assumptions about key/state encoding layout, and tight coupling between enum/message order and `funcvals[]`.
