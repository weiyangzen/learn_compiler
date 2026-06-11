# Research: sources/bpf-next/drivers/gpu/drm/radeon/radeon_pm.h

Source group: `group-001791-72c1032e78a0`
Grouped report: `Docs/researches/groups/group-001791-72c1032e78a0_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/radeon_pm.h`
Purpose: minimal private header exposing the PM ACPI entrypoint to the rest of the Radeon driver.

Important symbols/configuration:
- Declares only `void radeon_pm_acpi_event_handler(struct radeon_device *rdev);`.

Dependencies:
- Relies on `struct radeon_device` being visible from including translation units.

Integration role:
- Keeps the public surface of `radeon_pm.c` narrow; most PM internals stay file-local.

Risks:
- The header is intentionally sparse, so other PM entrypoints must be declared elsewhere or remain local; this limits accidental coupling but can make call-site discovery less obvious.

Study notes:
- This file signals that AC power/battery changes are one explicit cross-module PM trigger.
