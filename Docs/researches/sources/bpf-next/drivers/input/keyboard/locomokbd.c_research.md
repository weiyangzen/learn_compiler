# Research: sources/bpf-next/drivers/input/keyboard/locomokbd.c

Source group: `group-002019-b4d48174d74e`
Grouped report: `Docs/researches/groups/group-002019-b4d48174d74e_research.md`

## `sources/bpf-next/drivers/input/keyboard/locomokbd.c`
- Purpose: keyboard driver for Sharp Zaurus LoCoMo hardware, using IRQ-on-press plus timer-based rescans for release detection.
- Important symbols/config: fixed `locomokbd_keycode[]`; matrix helpers manipulate LoCoMo registers (`LOCOMO_KSC`, `LOCOMO_KIC`, `LOCOMO_KIB`); `locomokbd_scankeyboard()` scans 8 columns × 16 rows and implements long-press suspend behavior on `KEY_ESC`.
- Dependencies/integration: locomo bus driver, raw MMIO, IRQ plus timer; input device advertises `EV_KEY`, `EV_REP`, and `EV_PWR`.
- Risks/study notes: long-press suspend is implemented in software using scan cadence and `count_cancel`; driver reports every scanned key each pass instead of edge-only filtering, relying on input core deduplication semantics.
