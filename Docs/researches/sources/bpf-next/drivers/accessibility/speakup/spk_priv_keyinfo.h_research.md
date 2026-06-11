# Research: sources/bpf-next/drivers/accessibility/speakup/spk_priv_keyinfo.h

Source group: `group-001017-0d2a5e708d89`
Grouped report: `Docs/researches/groups/group-001017-0d2a5e708d89_research.md`

## `sources/bpf-next/drivers/accessibility/speakup/spk_priv_keyinfo.h`
- Purpose: defines Speakup internal command IDs and variable-adjustment pseudo-key codes.
- Important symbols/config: command constants `SPEAKUP_GOTO` through `READ_ALL_DOC`, `SPKUP_MAX_FUNC`, modifier sentinel `SPK_KEY`, edit-bit range markers, `VAR_START`, and increment/decrement key codes for numeric vars (`RATE_DEC`, `VOL_INC`, etc.).
- Dependencies: consumed by keymap generation/parsing and by `main.c` dispatch tables.
- Integration role: numeric ABI between textual keymap definitions, generated key tables, and runtime command handlers.
- Risks: ordering is semantically significant: `spkup_handler[]` in `main.c` and variable increment logic both depend on this exact sequence.
- Study notes: comments explicitly require dec/inc codes to stay adjacent and enum order to match variable IDs.
