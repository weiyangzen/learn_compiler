# Research: sources/bpf-next/include/linux/mfd/motorola-cpcap.h

Source group: `group-003777-ce305b348a80`
Grouped report: `Docs/researches/groups/group-003777-ce305b348a80_research.md`

## `sources/bpf-next/include/linux/mfd/motorola-cpcap.h`
- Purpose: register map and small helper API for the Motorola CPCAP PMIC/MFD, including revision/vendor decoding and interrupt sensing.
- Important symbols: vendor/revision macros, exhaustive register offsets across interrupt, clock, regulator, audio, charger, ADC, USB, GPIO, LED, one-wire, and test blocks; inline helpers `cpcap_get_revision()` and `cpcap_get_vendor()`.
- Dependencies/integration: uses `linux/device.h` and `linux/regmap.h`; helpers rely on `regmap_read()` and `dev_err()`, so child drivers can query silicon identity from the parent regmap.
- Risks: no include guard is visible in this snippet, so multiple inclusion safety depends on outer build context or omitted lines; register namespace is very large and easy to misuse without block context.
- Study notes: helper functions show the key integration style: child drivers should not decode raw version bits themselves. The header is especially useful as a stable register-offset source for regmap-based subdrivers.
