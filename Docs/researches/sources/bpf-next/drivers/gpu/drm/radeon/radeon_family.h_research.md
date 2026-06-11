# Research: sources/bpf-next/drivers/gpu/drm/radeon/radeon_family.h

Source group: `group-001789-86fc15e1991e`
Grouped report: `Docs/researches/groups/group-001789-86fc15e1991e_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/radeon_family.h`
- Purpose: Canonical enumeration of Radeon ASIC families and driver flag bits shared across KMS/non-KMS code.
- Important symbols/configuration: `enum radeon_family` from `CHIP_R100` through `CHIP_MULLINS`; `enum radeon_chip_flags` including `RADEON_FAMILY_MASK`, mobility/IGP/AGP/PCIe/PX flags.
- Dependencies: None beyond standard C headers included elsewhere.
- Integration role: Core taxonomy header. Probe tables encode `driver_data` using these enums/flags, and many source files branch on `rdev->family` or `rdev->flags`.
- Risks: Ordering is semantically important because many comparisons use `>= CHIP_*` ranges. Reordering would break generation tests throughout the driver.
- Study notes: This file is foundational for understanding all family-gated logic. Memorize the rough breakpoints: pre-R600, R600+, Evergreen/NI, SI, CIK.
