# Research: sources/bpf-next/include/linux/device/faux.h

Source group: `group-003752-be80242591e1`
Grouped report: `Docs/researches/groups/group-003752-be80242591e1_research.md`

## `sources/bpf-next/include/linux/device/faux.h`
- Purpose: simple helper API for creating driver-core-visible devices without a “real” bus/resource model.
- Important symbols/config: `struct faux_device`, `struct faux_device_ops`, creation/destruction APIs, and drvdata wrappers.
- Dependencies/integration: builds directly on `struct device`; intended for firmware-loading or similar attachment points where `platform_device` would be overkill.
- Risks/study notes: header comment makes the design intent explicit: no real resources, minimal bus/driver binding logic. Since this is a convenience abstraction, users still inherit normal device lifetime and callback correctness requirements from the core.
