# Research: sources/bpf-next/drivers/hid/bpf/progs/XPPen__ACK05.bpf.c

Source group: `group-001853-af0bf2998dd6`
Grouped report: `Docs/researches/groups/group-001853-af0bf2998dd6_research.md`

## `sources/bpf-next/drivers/hid/bpf/progs/XPPen__ACK05.bpf.c`
- Purpose: forces the ACK05 remote into raw/vendor mode, disables the default keyboard/stylus descriptors, appends synthetic raw pad/battery descriptors, and forwards normalized raw events.
- Important symbols/config: `HID_BPF_ASYNC_MAX_CTX 1`, descriptor sizes `102/177/109/36`, report IDs `PAD_REPORT_ID 6`, `RAW_PAD_REPORT_ID 0xf0`, `RAW_BATTERY_REPORT_ID 0xf2`, `VENDOR_REPORT_ID 2`, `last_button_state`, and async helper `switch_to_raw_mode`.
- Dependencies: uses `hid_report_helpers.h` plus `hid_bpf_async.h`; raw-mode enabling depends on sending a vendor output report (`magic_0`) via `hid_bpf_hw_output_report`.
- Integration role: `ack05_fix_rdesc` appends `fixed_rdesc_vendor` after the original 36-byte vendor descriptor so output reports keep working, while all other descriptors are replaced with disabled placeholders and renamed; `probe` initializes async state and immediately attempts the raw-mode switch on the vendor interface; `ack05_fix_events` forwards raw pad/battery subreports and retriggers raw-mode switching after reconnect notifications.
- Risks: raw-mode activation is based on opaque magic bytes and delayed async retries; descriptor appending instead of replacement assumes the original output-report layout must remain intact; comments admit ambiguity in multi-button firmware-mode key combinations, but the active path avoids that by preferring raw mode.
- Study notes: this file is the only one here using asynchronous HID-BPF callbacks; the synthetic vendor descriptor includes a stylus-like battery report specifically to avoid direct kernel battery polling.
