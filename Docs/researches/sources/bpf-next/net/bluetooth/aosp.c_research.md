# Research: sources/bpf-next/net/bluetooth/aosp.c

Source group: `group-004030-bdfc26e042e1`
Grouped report: `Docs/researches/groups/group-004030-bdfc26e042e1_research.md`

## `sources/bpf-next/net/bluetooth/aosp.c`
- Purpose: Implements Android AOSP vendor extension probing and Bluetooth Quality Report (BQR) enable/disable control.
- Important symbols: `aosp_do_open`, `aosp_do_close`, `aosp_has_quality_report`, `aosp_set_quality_report`; wire structs `aosp_rp_le_get_vendor_capa` and `aosp_bqr_cp`.
- Dependencies: HCI synchronous command helpers and `struct hci_dev` capability flags/fields.
- Integration role: On controller open, queries vendor capabilities and sets `hdev->aosp_quality_report` if supported; later provides a small policy API to toggle BQR through vendor opcodes.
- Risks: Capability struct versioning is length-sensitive; code guards old/short replies but relies on packed struct layout and vendor-specific opcodes. `event_mask` and interval are written as native-endian fields in a packed struct, so correctness depends on expected command encoding and host endianness assumptions in surrounding HCI command path.
- Study notes: Version numbers are treated as decimal-like `v0.98` encoded in a `u16`, not semantic version parsing. Older AOSP capability versions are tolerated but partially unsupported.
