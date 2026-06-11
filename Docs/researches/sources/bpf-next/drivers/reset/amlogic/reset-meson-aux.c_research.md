# Research: sources/bpf-next/drivers/reset/amlogic/reset-meson-aux.c

Source group: `group-003139-9014da6a8851`
Grouped report: `Docs/researches/groups/group-003139-9014da6a8851_research.md`

## `sources/bpf-next/drivers/reset/amlogic/reset-meson-aux.c`
Purpose: Auxiliary-bus front-end that exposes reset controllers for Meson clock subdevices using a shared parent regmap.

Important symbols/configuration: Static `meson_reset_param` instances describe reset count, level register offset, and whether toggle-style reset semantics are needed. `meson_reset_aux_ids[]` binds auxiliary device names like `a1-audio-clkc.rst-a1` to those parameter blocks.

Dependencies/integration: Pulls a regmap from `adev->dev.parent` via `dev_get_regmap()` and delegates all controller creation to `meson_reset_controller_register()` from the common core.

Risks/study notes: Probe fails with `-EINVAL` if the parent does not publish a regmap. All hardware semantics are table-driven; adding a new auxiliary-reset domain is mostly data plumbing.
