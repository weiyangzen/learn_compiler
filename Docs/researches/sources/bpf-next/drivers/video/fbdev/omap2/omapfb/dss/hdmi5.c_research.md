# Research: sources/bpf-next/drivers/video/fbdev/omap2/omapfb/dss/hdmi5.c

Source group: `group-003493-1bac1f0559f2`
Grouped report: `Docs/researches/groups/group-003493-1bac1f0559f2_research.md`

## `sources/bpf-next/drivers/video/fbdev/omap2/omapfb/dss/hdmi5.c`
- Purpose: top-level OMAP5/DRA7 HDMI platform driver, handling power/runtime PM, IRQs, output registration, EDID, display enable/disable, and audio-device integration.
- Important symbols: singleton `static struct omap_hdmi hdmi`, power helpers `hdmi_power_on_core()/full()`, IRQ handler `hdmi_irq_handler()`, HDMI ops table `hdmi_ops`, audio callbacks `hdmi_audio_*`, and component bind/unbind flow.
- Dependencies: Linux PM/runtime, regulator, OF graph, component framework, DSS manager APIs, PLL/PHY/WP/core submodules, and `omap-hdmi-audio` child platform device.
- Integration role: orchestrator for HDMI5 sub-blocks. It sequences regulator -> runtime PM -> PLL -> PHY -> core -> manager, and bridges DSS display ops plus audio ops to hardware submodules.
- Risks: global singleton means no multi-instance support; several paths use shared state split between mutex and spinlock; `read_edid()` uses `BUG_ON(r)` after runtime get; audio restore on re-enable mutates/uses saved shallow-copied config.
- Study notes: the IRQ path explicitly works around bogus simultaneous connect/disconnect interrupts by forcing RXDET; EDID reads temporarily force wrapper `SYSCONFIG` into no-idle mode.
