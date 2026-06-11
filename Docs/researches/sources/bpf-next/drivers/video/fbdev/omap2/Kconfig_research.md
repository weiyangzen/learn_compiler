# Research: sources/bpf-next/drivers/video/fbdev/omap2/Kconfig

Source group: `group-003490-ef3d1f3e2c0c`
Grouped report: `Docs/researches/groups/group-003490-ef3d1f3e2c0c_research.md`

## `sources/bpf-next/drivers/video/fbdev/omap2/Kconfig`
Purpose: top-level Kconfig gate for omap2+ fbdev support.

Important symbols/configuration: only includes the omap2 fbdev subtree if `OF && (ARCH_OMAP2PLUS || COMPILE_TEST)`.

Dependencies/integration role: hooks `drivers/video/fbdev/omap2/omapfb/Kconfig` into the kernel config tree.

Risks: OF is mandatory here, so non-DT omap2+ fbdev configurations are intentionally excluded.

Study notes: this file is just the menu entry gate; real options live below.
