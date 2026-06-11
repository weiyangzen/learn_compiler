# Research: sources/bpf-next/drivers/input/keyboard/hpps2atkbd.h

Source group: `group-002019-b4d48174d74e`
Grouped report: `Docs/researches/groups/group-002019-b4d48174d74e_research.md`

## `sources/bpf-next/drivers/input/keyboard/hpps2atkbd.h`
- Purpose: header-only scancode-to-keycode table for HP/RDI PS/2 AT-compatible keyboards using raw Set 2 scan codes.
- Important symbols/config: `CONFLICT()` macro switches several ambiguous mappings when `CONFIG_KEYBOARD_ATKBD_RDI_KEYCODES` is enabled; `C_07`, `C_11`, `C_14`, `C_58`, `C_61` encode HP vs RDI conflicts; large static table covers base and escaped scancodes.
- Dependencies/integration: intended for inclusion by another AT keyboard driver; relies on Linux `KEY_*` constants and compile-time selection only.
- Risks/study notes: this file is pure data, but semantics of conflicting keys are build-time fixed, not runtime-detected; literal `255` entry stands out as non-`KEY_*` sentinel and should be treated carefully by consumers.
