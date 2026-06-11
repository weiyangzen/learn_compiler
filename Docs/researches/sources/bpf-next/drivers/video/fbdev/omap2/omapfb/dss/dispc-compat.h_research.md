# Research: sources/bpf-next/drivers/video/fbdev/omap2/omapfb/dss/dispc-compat.h

Source group: `group-003491-eb06cc447248`
Grouped report: `Docs/researches/groups/group-003491-eb06cc447248_research.md`

## `sources/bpf-next/drivers/video/fbdev/omap2/omapfb/dss/dispc-compat.h`
Purpose: Public compatibility header exposing a minimal DISPC sync/IRQ helper API.

Important symbols/configuration: Declares `dispc_mgr_enable_sync()`, `dispc_mgr_disable_sync()`, `omap_dispc_wait_for_irq_interruptible_timeout()`, `dss_dispc_initialize_irq()`, and `dss_dispc_uninitialize_irq()`.

Dependencies: Uses `enum omap_channel` and `u32` types from included subsystem/kernel headers.

Integration role: Lets `apply.c` and other DSS code use DISPC IRQ/sync services without depending on the internal implementation details in `dispc-compat.c`.

Risks: Very thin abstraction; behavior is entirely defined by the `.c` file, especially timeout/error semantics.

Study notes: Useful mostly as an API boundary marker. Pair it with `dispc-compat.c` to understand who is expected to own interrupt setup.
