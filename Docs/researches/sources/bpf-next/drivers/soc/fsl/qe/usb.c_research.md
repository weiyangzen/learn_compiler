# Research: sources/bpf-next/drivers/soc/fsl/qe/usb.c

Source group: `group-003288-3fc48f2d066c`
Grouped report: `Docs/researches/groups/group-003288-3fc48f2d066c_research.md`

## `sources/bpf-next/drivers/soc/fsl/qe/usb.c`
- Purpose: tiny helper to select QE USB clock source and optionally program a BRG rate.
- Important symbols/config: `qe_usb_clock_set()` maps a subset of `enum qe_clock` values onto `QE_CMXGCR_USBCS*` selectors.
- Dependencies/integration: touches QE mux register `cmxgcr`, uses `cmxgcr_lock`, and calls `qe_setbrg()` for BRG-backed inputs.
- Risks/study notes: API is intentionally narrow; unsupported clocks return `-EINVAL`. The function does not validate the requested `rate` beyond forwarding it to BRG setup.
