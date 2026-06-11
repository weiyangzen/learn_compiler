# Research: sources/bpf-next/drivers/usb/dwc3/glue.h

Source group: `group-003412-80c6ed1359e2`
Grouped report: `Docs/researches/groups/group-003412-80c6ed1359e2_research.md`

## `sources/bpf-next/drivers/usb/dwc3/glue.h`
- Purpose: public interface between platform glue drivers and the common DWC3 core/role-specific code.
- Important symbols/configuration: `struct dwc3_properties`, `DWC3_DEFAULT_PROPERTIES`, `struct dwc3_probe_data`, and exported entry points such as `dwc3_core_probe()`, `dwc3_host_init()`, `dwc3_gadget_init()`, PM helpers, `dwc3_enable_susphy()`, and `dwc3_set_prtcap()`.
- Dependencies: `core.h` for controller types and register constants.
- Integration role: defines the supported contract for glue drivers that want standard probe/remove/PM handling or manual `skip_core_init_mode` sequencing.
- Risks: comments explicitly restrict several APIs to `skip_core_init_mode`; calling them outside that model would likely double-initialize or desynchronize core state. `dwc3_properties` is intentionally narrow, so platform quirks not represented here must live elsewhere.
- Study notes: read this as the control-plane map for DWC3: core init/exit, host init/exit, gadget init/exit, power management, and mode switching responsibilities.
