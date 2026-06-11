# Research: sources/bpf-next/sound/hda/codecs/realtek/realtek.c

Source group: `group-004222-f08ba3bfad41`
Grouped report: `Docs/researches/groups/group-004222-f08ba3bfad41_research.md`

## `sources/bpf-next/sound/hda/codecs/realtek/realtek.c`
Central helper implementation for Realtek HDA codecs: COEF access with PM-aware locking, GPIO state management, EAPD/PLL setup, SKU/customization parsing, generic parse/init/suspend/resume, beep setup, dual-codec handling, Dell/ASUS/Gigabyte fixups, LED integration, and the full combo-headset mode state machine. Key symbols include `alc_process_coef_fw()`, `alc_auto_parse_customize_define()`, `alc_parse_auto_config()`, `alc_alloc_spec()`, `alc_init()`, `alc_suspend()/alc_resume()`, and headset functions like `alc_fixup_headset_mode()` and `alc_update_headset_mode()`. It depends on the generic HDA parser/control framework, power management, LED class devices, and many codec-specific constants from the header; integration role is shared runtime policy and reusable fixup primitives consumed by all `alc*.c` frontends. Highest risks are the dense vendor-ID switch logic, extensive hard-coded COEF scripts with sleeps, concurrent PM/register access correctness around `coef_mutex`, and duplicated speaker-ID logic elsewhere (`cs35l41_hda.c`) that can drift.
