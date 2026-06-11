# Research: sources/bpf-next/drivers/video/fbdev/omap2/omapfb/dss/Makefile

Source group: `group-003491-eb06cc447248`
Grouped report: `Docs/researches/groups/group-003491-eb06cc447248_research.md`

## `sources/bpf-next/drivers/video/fbdev/omap2/omapfb/dss/Makefile`
Purpose: Object composition rules for the OMAP DSS module.

Important symbols/configuration: `omapdss-y` builds the core DSS stack from `core.o`, `dss.o`, `dss_features.o`, `dispc.o`, `dispc_coefs.o`, `display.o`, `output.o`, `dss-of.o`, `pll.o`, and `video-pll.o`, then adds the compatibility/sysfs layer (`manager*.o`, `overlay*.o`, `apply.o`, `dispc-compat.o`, `display-sysfs.o`). Feature-selected transport/output objects are added under the matching config symbols. `ccflags-$(CONFIG_FB_OMAP2_DSS_DEBUG) += -DDEBUG` enables debug logging.

Dependencies: Mirrors `Kconfig` selections exactly. `omapdss-boot-init.o` is built from `FB_OMAP2_DSS_INIT`; the main `omapdss.o` aggregates all listed objects under `FB_OMAP2_DSS`.

Integration role: Shows the subsystem split between hardware core, compatibility layer, output drivers, and debug support. It is the clearest map of what constitutes “core DSS” versus legacy/compat helpers.

Risks: Object aggregation means symbol/link dependencies are tight; conditional omissions can remove entire driver families or debug APIs. Debug logging is compile-time, not runtime-only.

Study notes: Use this as the index for source navigation. The grouping comments are meaningful and align with the architecture seen in `apply.c`, `dispc.c`, and `display*.c`.
