# Research: sources/bpf-next/drivers/bus/ti-sysc.c

Source group: `group-001080-7cb98b2a28fe`
Grouped report: `Docs/researches/groups/group-001080-7cb98b2a28fe_research.md`

## `sources/bpf-next/drivers/bus/ti-sysc.c`
Purpose: TI interconnect target wrapper driver for OMAP/AM/DRA SoCs. It owns wrapper register parsing, clock/reset control, runtime PM, suspend/resume, child population, and a large quirk layer for module-specific behavior.

Important symbols/configuration: `struct sysc` is the per-device state carrier; `struct sysc_capabilities` and `struct sysc_regbits` describe register layouts by compatible; `sysc_revision_quirks[]` maps base/revision/register layout to quirk bitmasks and names; `sysc_match[]` binds DT compatibles like `ti,sysc-omap2`, `ti,sysc-omap4`, `ti,sysc-pruss`; DTS properties parsed here include `clock-names`, `ti,sysc-mask`, `ti,sysc-midle`, `ti,sysc-sidle`, `ti,syss-mask`, `ti,sysc-delay-us`, `ti,hwmods`, and boolean quirk flags.

Dependencies: deep use of Linux clock/reset/runtime-PM/device-tree/platform APIs, `linux/platform_data/ti-sysc.h`, and `dt-bindings/bus/ti-sysc.h`. It also depends on SoC identification via `soc_device_match()` and CPU PM notifiers for context-loss restoration.

Integration role: `sysc_probe()` builds module state in phases: detect SoC/static policy, parse DT/module ranges/registers, derive capability masks/idlemodes, discover clocks/resets, apply early/revision quirks, initialize the module, enable runtime PM, populate child platform devices, and optionally schedule deferred idle. Child devices inherit clock aliases via a platform bus notifier, and parent-child runtime PM is mediated by `sysc_child_runtime_suspend/resume()`.

Risks: this file is quirk-dense and ordering-sensitive. Early/base-address quirks must run before revision reads; some reset flows require optional clocks or device-private pre/post-reset callbacks; 16-bit register access is special-cased for I2C revision registers; context-loss detection assumes `SYSCONFIG` changes after loss; global `sysc_soc` state and notifier-managed lists add cross-instance coupling. Bugs here can break reset/idle behavior across many unrelated TI IP blocks.

Study notes: trace `sysc_probe() -> sysc_init_module() -> sysc_enable_module()/sysc_reset()` first. Then study quirk attachment in `sysc_init_early_quirks()`, `sysc_init_revision_quirks()`, and `sysc_init_module_quirks()`. The PM model is split between direct wrapper control and legacy platform callbacks, with deferred idle used to preserve early console / no-reset-on-init cases.
