# Research: sources/bpf-next/drivers/hid/hid-cmedia.c

Source group: `group-001857-5fabc1ce81d8`
Grouped report: `Docs/researches/groups/group-001857-5fabc1ce81d8_research.md`

## `sources/bpf-next/drivers/hid/hid-cmedia.c`
- Purpose: Two CMedia-specific drivers in one file: one for CM6533 audio-jack insert/remove switch events, and one descriptor-fixup-only driver for HS-100B mute-button hardware.
- Important symbols/config: raw-event signatures `ji_in`, `ji_out`, `ji_sfx` detect headphone plug state from 16-byte packets; `struct cmhid` stores the forced HID input device; `hs100b_rdesc_fixed` corrects the HS-100B descriptor so microphone mute has a real usage.
- Dependencies: HID raw-event and input-configured hooks, switch input events (`EV_SW` / `SW_HEADPHONE_INSERT`), explicit driver registration/unregistration instead of `module_hid_driver`.
- Integration role: `cmhid_probe` forces HID input and hiddev, suppresses normal input mapping (`return -1`), then reports jack insertion/removal manually from raw packets; the second driver only supplies `report_fixup`.
- Risks/study notes: CM6533 logic is entirely signature-based and ignores all other reports; battery-style dual-driver module init/exit means failure ordering matters, but the code handles rollback for the second registration.
