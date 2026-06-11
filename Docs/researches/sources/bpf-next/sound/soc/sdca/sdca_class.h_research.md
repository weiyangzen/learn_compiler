# Research: sources/bpf-next/sound/soc/sdca/sdca_class.h

Source group: `group-004383-4db0184d1be9`
Grouped report: `Docs/researches/groups/group-004383-4db0184d1be9_research.md`

## `sources/bpf-next/sound/soc/sdca/sdca_class.h`
- Purpose: Shared internal header for SDCA class/core-function coordination.
- Key symbols: `struct sdca_class_drv` holds the parent device, device-level regmap, `sdw_slave`, parsed function array, allocated IRQ info, a shared regmap mutex, an init-serialization mutex, boot work, attach completion, and an `attached` flag.
- Dependencies/integration: included by both `sdca_class.c` and `sdca_class_function.c`; the `init_lock` is specifically used to serialize function boot/resume initialization.
- Risks/study notes: this is the cross-layer contract for synchronization; changes here directly affect suspend/resume and multi-function concurrency behavior.
