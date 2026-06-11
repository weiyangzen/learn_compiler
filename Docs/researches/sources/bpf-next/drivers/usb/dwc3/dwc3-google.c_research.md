# Research: sources/bpf-next/drivers/usb/dwc3/dwc3-google.c

Source group: `group-003410-cf2dcc4ea692`
Grouped report: `Docs/researches/groups/group-003410-cf2dcc4ea692_research.md`

## `sources/bpf-next/drivers/usb/dwc3/dwc3-google.c`
- Purpose: Google-specific glue driver integrating power domains, bulk resets/clocks, PME wake IRQs, host hibernation/power-gating coordination, and optional USB2-only configuration.
- Important symbols/config: `struct dwc3_google`, reset init `dwc3_google_rst_init`, PMU state helper `dwc3_google_set_pmu_state`, PME IRQ flow `dwc3_google_clear_pme_irqs`/`dwc3_google_resume_irq`, power-domain init/deinit, `is_hibernation`, `is_usb2only`.
- Dependencies: syscon/regmap, PM domains and device links, bulk clocks/resets, threaded IRQs, DWC3 core PM entry points.
- Integration role: adds a platform-specific suspend model where host-mode runtime/system suspend may become hibernation instead of full teardown; also coordinates separate “psw” and “top” power domains around the core.
- Risks: suspend/resume logic is split between generic DWC3 PM and Google wrapper PM, with special host hibernation behavior; PME IRQ clearing uses required write-1/write-0 semantics and must stay consistent with hardware; top-domain wakeup handling is easy to break if device-link or notifier ordering changes.
- Study notes: focus on `dwc3_google_suspend/resume` after understanding `dwc3_suspend_common`; this file is essentially a policy layer deciding when the core should be power-gated versus left in a wake-capable hibernation state.
