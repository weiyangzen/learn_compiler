# Research: sources/bpf-next/drivers/input/sparse-keymap.c

Source group: `group-002031-1c533eed2a2e`
Grouped report: `Docs/researches/groups/group-002031-1c533eed2a2e_research.md`

## `sources/bpf-next/drivers/input/sparse-keymap.c`
- Purpose: reusable helper library for sparse scan-code-to-event tables used by input drivers.
- Important symbols/config: lookup helpers (`sparse_keymap_entry_from_scancode`, `_from_keycode`, `_by_index`), setup API (`sparse_keymap_setup`), and reporting APIs (`sparse_keymap_report_entry`, `_report_event`).
- Dependencies/integration: works on `input_dev->keycode` storing a copied `struct key_entry[]` terminated by `KE_END`; configures `evbit/keybit/swbit/mscbit` and installs `getkeycode/setkeycode` callbacks on the input device.
- Risks/study notes: only `KE_KEY` entries participate in index-based keycode remapping; unknown scancodes intentionally emit `KEY_UNKNOWN` plus `MSC_SCAN` as a debugging aid; callers must provide a correctly terminated keymap array.
