# Research: sources/bpf-next/drivers/input/keyboard/jornada680_kbd.c

Source group: `group-002019-b4d48174d74e`
Grouped report: `Docs/researches/groups/group-002019-b4d48174d74e_research.md`

## `sources/bpf-next/drivers/input/keyboard/jornada680_kbd.c`
- Purpose: polled keyboard matrix driver for HP Jornada 620/660/680/690 handhelds.
- Important symbols/config: hardware port constants (`PCCR`..`PLDR`); fixed `jornada_scancodes[]`; low-level scan routine `jornada_scan_keyb()` manually toggles PD/PE lines and reads multiple port groups; poll handler `jornadakbd680_poll()` compares `new_scan` vs `old_scan`.
- Dependencies/integration: uses `input_setup_polling()` instead of IRQs; reports `MSC_SCAN` plus keys through Linux input core.
- Risks/study notes: raw MMIO sequencing and magic register values are entirely platform-specific; table contains literal nonstandard value `249`; only first 128 entries are advertised in `keybit`, while scan buffer length is 18 bytes.
