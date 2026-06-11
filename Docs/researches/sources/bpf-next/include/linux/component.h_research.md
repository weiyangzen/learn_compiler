# Research: sources/bpf-next/include/linux/component.h

Source group: `group-003750-ec59db889528`
Grouped report: `Docs/researches/groups/group-003750-ec59db889528_research.md`

## `sources/bpf-next/include/linux/component.h`
Purpose: aggregate-driver/component framework API for coordinating multi-device drivers that bind only when all required pieces are present.

- Important symbols: `struct component_ops`, `struct component_master_ops`, registration APIs (`component_add*`, `component_del`, `component_master_add_with_match`, `component_master_del`), bind/unbind helpers, match-building helpers (`component_match_add*`), compare/release helpers.
- Dependencies: relies on `struct device` and an internal `struct component_match`.
- Integration role: used by subsystems where one logical device is assembled from several independently probed component devices.
- Risks: lifetime is explicit; comments warn aggregate-driver resources cannot rely on `devm` because aggregate lifetime does not match any underlying `struct device`.
- Study notes: the framework is built around deferred matching plus bind ordering, not bus enumeration.
