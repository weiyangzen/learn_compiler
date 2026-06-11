# Research: sources/bpf-next/drivers/hid/bpf/progs/XPPen__Artist24.bpf.c

Source group: `group-001854-f9ff176455d4`
Grouped report: `Docs/researches/groups/group-001854-f9ff176455d4_research.md`

## `sources/bpf-next/drivers/hid/bpf/progs/XPPen__Artist24.bpf.c`
- Purpose: HID-BPF fixup for XP-Pen Artist 24 / Artist 24 Pro stylus interfaces. It rewrites the report descriptor and filters bad pen-event sequences caused by firmware misusing the eraser bit.
- Important symbols/configuration: `VID_UGEE`, `PID_ARTIST_24`, `PID_ARTIST_24_PRO`, `HID_BPF_CONFIG(...)`, `fixed_rdesc[]`, state-bit macros (`TIP_SWITCH`, `BARREL_SWITCH`, `ERASER`, `IN_RANGE`), `prev_state`, `hid_fix_rdesc_xppen_artist24`, `xppen_24_fix_eraser`, `probe`.
- Dependencies: relies on `hid_bpf_get_data()`, `HID_BPF_RDESC_FIXUP`, `HID_BPF_DEVICE_EVENT`, `HID_BPF_OPS`, `HID_IGNORE_EVENT`, `BIT()`, and BPF section macros from the shared headers.
- Integration role: `hid_rdesc_fixup` replaces the descriptor so userspace sees `Secondary Barrel Switch` instead of `Eraser`; `hid_device_event` suppresses false out-of-proximity and impossible tip+eraser transitions; `probe` gates attachment to 107-byte descriptors whose byte 17 is still the original eraser usage.
- Risks: `prev_state` is a single static byte, so state tracking is not visibly scoped per device/report stream in this file; descriptor replacement is hardcoded and offset-sensitive; the event filter assumes 10-byte reports and specific firmware behavior.
- Study notes: the key behavioral rule is “ignore bogus releases while the tip was previously down” and “ignore simultaneous `TIP_SWITCH|ERASER` changes,” because those are treated as firmware-emulated eraser transitions rather than real pen state changes.
