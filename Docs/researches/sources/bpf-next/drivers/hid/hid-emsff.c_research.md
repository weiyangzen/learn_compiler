# Research: sources/bpf-next/drivers/hid/hid-emsff.c

Source group: `group-001858-332f8dbfe26e`
Grouped report: `Docs/researches/groups/group-001858-332f8dbfe26e_research.md`

## `sources/bpf-next/drivers/hid/hid-emsff.c`
- Purpose / integration: memless rumble support for the EMS Trio Linker Plus II by taking over force-feedback handling from generic HID FF.
- Important symbols / dependencies: `emsff_init()` finds the first HID output report, checks field/value capacity, seeds an initial report, and registers `FF_RUMBLE`; `emsff_play()` scales 16-bit weak/strong magnitudes down to device bytes and submits a `HID_REQ_SET_REPORT`.
- Risks: like other small FF HID drivers, it hard-codes the output report layout and assumes the first output report is the correct one; no device-specific fallback exists if firmware layout differs.
- Study notes: compare this with `hid-dr.c`; the structure is almost the same, but the report byte protocol is simpler and always uses bytes 1 and 2 for weak/strong intensity.
