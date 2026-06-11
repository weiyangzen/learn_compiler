# Research: sources/bpf-next/drivers/hid/hid-viewsonic.c

Source group: `group-001867-055fb9bb1f49`
Grouped report: `Docs/researches/groups/group-001867-055fb9bb1f49_research.md`

## `sources/bpf-next/drivers/hid/hid-viewsonic.c`
Purpose: replaces the broken report descriptor of the ViewSonic/Signotec PD1011 signature pad with a fixed stylus descriptor.

Important symbols/configuration: `PD1011_RDESC_ORIG_SIZE` gates replacement; `pd1011_rdesc_fixed[]` defines corrected X/Y ranges, in-range/tip bits, and pressure field; `viewsonic_report_fixup()` swaps the descriptor only for matching product IDs and exact original size.

Dependencies/integration: pure report-fixup HID driver bound to two vendor/product combinations representing the same hardware.

Risks: exact-size matching means descriptor revisions outside the known 408-byte original are left untouched; full fixed descriptor must stay aligned with actual report packet format. Study notes: similar pattern to `hid-topre.c`, but uses whole-descriptor replacement instead of byte patching.
