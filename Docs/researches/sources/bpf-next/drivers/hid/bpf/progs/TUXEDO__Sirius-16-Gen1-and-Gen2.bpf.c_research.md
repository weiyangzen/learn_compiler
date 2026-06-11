# Research: sources/bpf-next/drivers/hid/bpf/progs/TUXEDO__Sirius-16-Gen1-and-Gen2.bpf.c

Source group: `group-001853-af0bf2998dd6`
Grouped report: `Docs/researches/groups/group-001853-af0bf2998dd6_research.md`

## `sources/bpf-next/drivers/hid/bpf/progs/TUXEDO__Sirius-16-Gen1-and-Gen2.bpf.c`
- Purpose: event-layer filter that suppresses unintended `F13` key presses from a TUXEDO laptop keyboard by zeroing both array-based and bitfield-based encodings.
- Important symbols/config: single `HID_DEVICE` match `(0x048D, 0x8910)`, `expected_length 37`, `expected_report_id 1`, and hardcoded target usage `0x68` (`F13`).
- Dependencies: only `HID_BPF_DEVICE_EVENT`; no probe function and no descriptor fixup.
- Integration role: `ignore_key_fix_event` checks report size and ID, clears `0x68` from the first six-key rollover array (`data[3..8]`), and clears bit 0 in `data[22]` for the additional-key bitmap path.
- Risks: assumes a very specific 37-byte keyboard report format; without a probe gate, applicability rests entirely on `HID_BPF_CONFIG`; the bitfield clear is hardcoded and only correct if the 7th+ key bitmap starts where comments describe.
- Study notes: this file is unusual in the set because it operates purely on live events and does not expose a `probe` section.
