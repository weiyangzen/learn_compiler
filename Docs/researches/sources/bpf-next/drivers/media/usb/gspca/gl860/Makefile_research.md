# Research: sources/bpf-next/drivers/media/usb/gspca/gl860/Makefile

Source group: `group-002256-93593ba3bfa8`
Grouped report: `Docs/researches/groups/group-002256-93593ba3bfa8_research.md`

## `sources/bpf-next/drivers/media/usb/gspca/gl860/Makefile`
- Purpose: Build recipe for the GL860 driver module.
- Important symbols/configuration: Produces `gspca_gl860.o` from `gl860.o` plus sensor-specific translation units `gl860-mi1320.o`, `gl860-ov2640.o`, `gl860-ov9655.o`, `gl860-mi2020.o`; adds `-I$(srctree)/drivers/media/usb/gspca`.
- Dependencies/integration: Couples the bridge core with all supported sensors into one module.
- Risks: Sensor support is statically linked into one object, so symbol/interface mismatches across files matter.
- Study notes: The include path shows these files depend on shared GSPCA headers outside the subdirectory.
