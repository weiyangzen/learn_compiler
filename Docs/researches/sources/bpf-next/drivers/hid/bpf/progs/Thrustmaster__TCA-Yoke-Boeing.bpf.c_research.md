# Research: sources/bpf-next/drivers/hid/bpf/progs/Thrustmaster__TCA-Yoke-Boeing.bpf.c

Source group: `group-001853-af0bf2998dd6`
Grouped report: `Docs/researches/groups/group-001853-af0bf2998dd6_research.md`

## `sources/bpf-next/drivers/hid/bpf/progs/Thrustmaster__TCA-Yoke-Boeing.bpf.c`
- Purpose: hides a bogus axis-like input on the TCA Yoke Boeing by converting two vendor-defined input items from data to constant.
- Important symbols/config: device VID/PID, expected descriptor size `148`, and patched input bytes at offsets `91` and `104` once corresponding `0x81` tags are found.
- Dependencies: descriptor-only; no report-helper macros.
- Integration role: `hid_fix_rdesc_tca_yoke` first checks descriptor length and basic descriptor identity, then changes the two vendor-defined input fields from `0x02` to `0x03`; `probe` only rejects already-fixed descriptors by inspecting `ctx->rdesc[91]`.
- Risks: `probe` does not explicitly validate descriptor size or set success on the good path, so correctness depends on surrounding HID-BPF defaults; only partial identity checks are performed before patching.
- Study notes: comments explain that this is a “short version” fix that edits only two fields rather than replacing the entire descriptor, targeting the unwanted `ABS_MISC`-like exposure.
