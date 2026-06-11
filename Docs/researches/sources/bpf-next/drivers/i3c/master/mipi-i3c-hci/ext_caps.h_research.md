# Research: sources/bpf-next/drivers/i3c/master/mipi-i3c-hci/ext_caps.h

Source group: `group-001919-1e5c17198b28`
Grouped report: `Docs/researches/groups/group-001919-1e5c17198b28_research.md`

## `sources/bpf-next/drivers/i3c/master/mipi-i3c-hci/ext_caps.h`
- Purpose: shared definitions for extended-capability parsing.
- Important symbols: `MIPI_VENDOR_NXP` constant and parser declaration `i3c_hci_parse_ext_caps()`.
- Integration role: included by `core.c` and `ext_caps.c`; the vendor ID constant drives the NXP quirk path.
- Study notes: intentionally minimal header, with almost all decoding kept private to `ext_caps.c`.
