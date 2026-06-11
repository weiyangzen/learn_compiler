# Research: sources/bpf-next/drivers/platform/x86/dual_accel_detect.h

Source group: `group-003083-45c2ee515341`
Grouped report: `Docs/researches/groups/group-003083-45c2ee515341_research.md`

## `sources/bpf-next/drivers/platform/x86/dual_accel_detect.h`
Purpose: small helper for detecting 2-in-1 hinge-angle designs by inferring the presence of paired accelerometers from ACPI/I2C enumeration. Important symbols are `dual_accel_detect_bosc0200()` and `dual_accel_detect()`, which check several known ACPI ID schemes (`KIOX010A/KIOX020A`, `DUAL250E`, `BOSC0200`). Dependencies are ACPI device lookup and I2C ACPI client counting. Integration role: other platform/x86 drivers can include this header and suppress unreliable firmware tablet-mode reporting on systems where userspace can derive mode from dual accelerometers instead. Study note: this is header-only static helper logic, so inclusion site determines actual linkage and call sites.
