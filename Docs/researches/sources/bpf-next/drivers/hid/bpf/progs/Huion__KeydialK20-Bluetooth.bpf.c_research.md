# Research: sources/bpf-next/drivers/hid/bpf/progs/Huion__KeydialK20-Bluetooth.bpf.c

Source group: `group-001853-af0bf2998dd6`
Grouped report: `Docs/researches/groups/group-001853-af0bf2998dd6_research.md`

## `sources/bpf-next/drivers/hid/bpf/progs/Huion__KeydialK20-Bluetooth.bpf.c`
- Purpose: converts the Bluetooth Keydial K20 from multiple keyboard/consumer/mouse style reports into a single tablet-pad-style synthetic report while disabling the silent puck node.
- Important symbols/config: `BT_PAD_REPORT_DESCRIPTOR_LENGTH`, `BT_PUCK_REPORT_DESCRIPTOR_LENGTH`, input report IDs `1/2/5`, synthetic `OUR_REPORT_ID 11`, and persistent `last_button_state`.
- Dependencies: uses `hid_report_helpers.h` to build a synthetic keypad/tablet-function-keys descriptor with 19 logical buttons plus wheel; no udev vendor-mode switching is involved for Bluetooth.
- Integration role: `k20_bt_fix_rdesc` replaces the active pad descriptor and disables the unused puck descriptor; `k20_bt_fix_events` decodes keyboard shortcut packets into bit positions, tracks the wheel-center Play/Pause button via consumer control report `2`, and maps mouse report `5` wheel deltas into the synthetic report.
- Risks: button decoding depends on a hardcoded usage-to-button table and modifier interpretation; consumer control logic only recognizes `PlayPause` (`0xcd`); wheel delta is copied verbatim from the mouse report without range normalization beyond the descriptor.
- Study notes: the synthetic report reserves buttons 1-10 as standard button usages and 0x31-0x3a for higher-numbered pad buttons; this mirrors the USB Keydial mapping but works entirely within the existing Bluetooth event stream.
