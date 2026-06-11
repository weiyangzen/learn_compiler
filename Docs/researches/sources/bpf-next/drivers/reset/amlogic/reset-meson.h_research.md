# Research: sources/bpf-next/drivers/reset/amlogic/reset-meson.h

Source group: `group-003139-9014da6a8851`
Grouped report: `Docs/researches/groups/group-003139-9014da6a8851_research.md`

## `sources/bpf-next/drivers/reset/amlogic/reset-meson.h`
Purpose: Shared interface between Meson reset modules.

Important symbols/configuration: `struct meson_reset_param` is the central hardware-description contract: reset ops, count, reset register offset, level register offset, and active-low level semantics. Declares `meson_reset_controller_register()` and exported ops symbols.

Dependencies/integration: Included by `reset-meson.c`, `reset-meson-aux.c`, and `reset-meson-common.c`.

Risks/study notes: Minimal ABI surface; the struct layout effectively defines the extension point for new Meson reset domains.
