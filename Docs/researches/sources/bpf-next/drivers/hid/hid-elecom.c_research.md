# Research: sources/bpf-next/drivers/hid/hid-elecom.c

Source group: `group-001858-332f8dbfe26e`
Grouped report: `Docs/researches/groups/group-001858-332f8dbfe26e_research.md`

## `sources/bpf-next/drivers/hid/hid-elecom.c`
- Purpose / integration: descriptor-fixup-only driver for Elecom mice/trackballs whose reported button counts or wheel descriptors are wrong for Linux.
- Important symbols / dependencies: `mouse_button_fixup()` patches report descriptor bytes in place after validating expected marker bytes; `elecom_report_fixup()` selects product-specific offsets and replacement button counts, plus one BM084 horizontal-wheel fix.
- Risks: every fix is offset-based and tied to a specific descriptor shape; new firmware revisions can silently miss the fix or, if guards were weakened, patch the wrong bytes.
- Study notes: this file is mostly a catalog of product-specific descriptor layouts; the offset comments are the real maintenance documentation.
