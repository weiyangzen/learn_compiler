# Research: sources/bpf-next/drivers/regulator/wm8400-regulator.c

Source group: `group-003134-906e63c46c7f`
Grouped report: `Docs/researches/groups/group-003134-906e63c46c7f_research.md`

## `sources/bpf-next/drivers/regulator/wm8400-regulator.c`
- Purpose: regulator support for WM8400 exposing four LDOs and two DCDCs through simple static descriptors plus a helper for MFD-side subdevice registration.
- Key symbols/config: LDOs use `wm8400_ldo_ranges[]` and regmap-backed selector ops; DCDCs use linear voltage selectors and custom mode mapping where `FAST` means force-PWM active, `NORMAL` means active, and `IDLE` means standby in datasheet terms.
- Integration, risks, study notes: probe derives the parent `struct wm8400` from the platform device array element, uses parent regmap, and registers the descriptor at `pdev->id`; exported `wm8400_register_regulator()` seeds one `platform_device` slot per regulator, but it does not bounds-check `reg`, so callers must provide a valid index.
