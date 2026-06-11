# Research: sources/bpf-next/drivers/reset/reset-rzv2h-usb2phy.c

Source group: `group-003140-efd19f78be2b`
Grouped report: `Docs/researches/groups/group-003140-efd19f78be2b_research.md`

## `sources/bpf-next/drivers/reset/reset-rzv2h-usb2phy.c`
- Purpose: Renesas RZ/V2H(P) USB2 PHY reset controller driven entirely by regmap write sequences, plus auxiliary-device registration for a mux helper.
- Key symbols: `rzv2h_usb2phy_reset_of_data` packages `init_seq/assert_seq/deassert_seq`, status register/bit mask, and is selected by compatible string; assert/deassert are `regmap_multi_reg_write()` wrappers.
- Dependencies/integration: depends on regmap MMIO, shared deasserted reset from parent, runtime PM, one-reset-cell-less OF translation, and `__devm_auxiliary_device_create()` for `"vbenctl"` child mux registration.
- Risks/study notes: status path ignores `regmap_read()` error and returns bit comparison result regardless; only one reset line per device is exposed even though the underlying sequences touch multiple registers; sequencing correctness is entirely data-driven.
