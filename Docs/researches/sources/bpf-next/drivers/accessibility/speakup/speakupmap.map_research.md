# Research: sources/bpf-next/drivers/accessibility/speakup/speakupmap.map

Source group: `group-001017-0d2a5e708d89`
Grouped report: `Docs/researches/groups/group-001017-0d2a5e708d89_research.md`

## `sources/bpf-next/drivers/accessibility/speakup/speakupmap.map`
- Purpose: source keymap describing Speakup command bindings in a textual DSL.
- Important symbols/config: binds keypad, function keys, and `spk` modifier combos to command names like `say_word`, `speakup_goto`, `toggle_cursoring`, `read_all_doc`, plus variable increment/decrement pseudo-commands like `vol_inc`.
- Dependencies: consumed by keymap tooling/generated data, and aligned with command constants in `spk_priv_keyinfo.h` and handlers in `main.c`.
- Integration role: declarative default review-command layout that becomes the compiled `spk_key_defaults` table.
- Risks: correctness depends on exact symbolic naming consistency across map, generator, and command enums.
- Study notes: “double” and `ctrl spk` forms map to alternate command layers; keypad and letter-driven bindings coexist.
