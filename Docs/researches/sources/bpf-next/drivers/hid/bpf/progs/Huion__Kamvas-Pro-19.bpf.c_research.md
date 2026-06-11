# Research: sources/bpf-next/drivers/hid/bpf/progs/Huion__Kamvas-Pro-19.bpf.c

Source group: `group-001853-af0bf2998dd6`
Grouped report: `Docs/researches/groups/group-001853-af0bf2998dd6_research.md`

## `sources/bpf-next/drivers/hid/bpf/progs/Huion__Kamvas-Pro-19.bpf.c`
- Purpose: fixes Huion Kamvas Pro 19/27 pen descriptor semantics and rewrites pen events so the third stylus button no longer collides with eraser/invert handling.
- Important symbols/config: two PIDs (`0x006B`, `0x006c`), exact device names, `TEST_PREFIX`, descriptor-size gates (`PRE_240524_RDESC_SIZE`, `FW_240524_RDESC_SIZE`), and runtime flags `prev_was_out_of_range` / `in_eraser_mode`.
- Dependencies: only descriptor/event fixup helpers from `hid_bpf` are used; the large `fixed_rdesc` blob patches the pen block and preserves the rest of the multitouch descriptor, with firmware-aware truncation/copy length.
- Integration role: `hid_fix_rdesc_huion_kamvas_pro_19` swaps in the fixed descriptor for both old and newer firmware layouts; `kamvas_pro_19_fix_3rd_button` copies the original Invert bit into a new button slot unless the state machine detects true eraser mode; `probe` verifies descriptor size, unfixed marker byte, and device name.
- Risks: descriptor copy length differs between firmware generations and depends on exact known sizes; eraser detection is inferred from an out-of-range precondition and may fail if firmware event ordering changes; global booleans are shared across events.
- Study notes: the descriptor explicitly changes `Secondary Tip Switch` to `Secondary Barrel Switch`, inserts a `Button`-page usage for stylus button 3, and keeps support for a firmware variant that appends extra collections after byte 328.
