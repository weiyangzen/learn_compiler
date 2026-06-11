# Research: sources/bpf-next/drivers/gpu/drm/tegra/dpaux.c

Source group: `group-001809-14c2a05d1e7a`
Grouped report: `Docs/researches/groups/group-001809-14c2a05d1e7a_research.md`

## `sources/bpf-next/drivers/gpu/drm/tegra/dpaux.c`
Purpose: Tegra DPAUX controller driver implementing DP AUX transfers, HPD IRQ handling, pad mux/power control, pinctrl glue, runtime PM, and attach/detach helpers for Tegra outputs.

Important symbols/configuration:
- Core struct: `tegra_dpaux` wraps `drm_dp_aux`, MMIO, clocks/reset/regulator, work item, and optional pinctrl registration.
- AUX transfer path: `tegra_dpaux_transfer()`, `tegra_dpaux_write_fifo()`, `tegra_dpaux_read_fifo()`.
- HPD/IRQ path: `tegra_dpaux_irq()`, deferred `tegra_dpaux_hotplug()`.
- Pad control: `tegra_dpaux_pad_config()`, `tegra_dpaux_pad_power_up()/down()`.
- External integration helpers: `drm_dp_aux_find_by_of_node()`, `drm_dp_aux_attach()/detach()/detect()/enable()/disable()`.

Dependencies:
- Linux clk/reset/regulator/PM/workqueue/pinctrl/platform APIs.
- DRM DP AUX core, AUX bus population, panel/connector hotplug helper.
- Local `dp.h`, `dpaux.h`, `drm.h`, `trace.h`.

Integration role:
- Supplies the physical AUX channel object used by DP/eDP output code.
- Maintains a global list keyed by OF node so outputs can discover the right AUX controller.
- Supports dual use of pads: default I2C mode for HDMI DDC, AUX mode when DP is active.

Risks:
- In `tegra_dpaux_transfer()`, readback handling tests `msg->reply == DP_AUX_NATIVE_REPLY_ACK` before `msg->reply` is assigned from hardware `reply`; that condition likely uses stale input state.
- Probe uses `pm_runtime_get_sync()` without checking its return value.
- `drm_dp_aux_attach()` enables panel regulator before repeated detect polling, but timeout/error exits do not visibly undo that enable.
- `drm_dp_aux_detach()` clears `output` only in the panel-present branch, so non-panel users leave `dpaux->output` stale.

Study notes:
- The driver is both a low-level MMIO AUX transport and a system integration point for HPD/pad muxing.
- The 16-byte FIFO limit is hard enforced; larger AUX payloads rely on upper-layer chunking.
