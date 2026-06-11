# Research: sources/bpf-next/drivers/accessibility/speakup/main.c

Source group: `group-001017-0d2a5e708d89`
Grouped report: `Docs/researches/groups/group-001017-0d2a5e708d89_research.md`

## `sources/bpf-next/drivers/accessibility/speakup/main.c`
- Purpose: core Speakup engine for console review, keyboard interception, cursor tracking, screen parsing, speech buffering policy, global defaults, and module init/exit.
- Important symbols/config: global punctuation/classification tables `spk_punc_info`, `spk_characters`, `spk_default_chars`, `spk_chartab`, `default_chartab`; keymap state `spk_key_buf`, `spk_our_keys`; notifier hooks `keyboard_notifier_block`, `vt_notifier_block`; review command dispatch `spkup_handler`; runtime vars table `spk_vars`.
- Dependencies: Linux VT/keyboard/notifier APIs, global synth abstraction (`synth`, `synth_printf`, `synth_putwc_s`, `spk_do_flush`, `speakup_thread`), selection helpers, sysfs setup in `kobjects.c`, and variable registration helpers from other Speakup code.
- Integration role: central coordinator that converts console/keyboard events into speech output and exposes common defaults consumed by all synth drivers and sysfs handlers.
- Risks: extensive shared mutable global state guarded mostly by `speakup_info.spinlock`; many long code paths inside notifier/timer context; behavior depends on screen cell interpretation and custom chartab semantics; read-all/cursor/highlight modes have intricate timer-driven state machines that are easy to regress.
- Study notes: `spkup_write` is the key speech emission filter, deciding whether to synthesize raw chars, names, punctuation, or repeat-count messages; `speakup_init` registers vars, loads keymap defaults, allocates per-console state, creates sysfs, registers notifiers, and starts the background thread.
