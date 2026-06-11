# Research: sources/bpf-next/drivers/usb/dwc2/drd.c

Source group: `group-003406-a66a9fd6335f`
Grouped report: `Docs/researches/groups/group-003406-a66a9fd6335f_research.md`

## `sources/bpf-next/drivers/usb/dwc2/drd.c`
Purpose: dual-role/role-switch support for DWC2, implementing software override of OTG session-valid signals and integrating with the Linux `usb_role_switch` framework.

Important symbols/configuration:
- Override macro/helper: `dwc2_ovr_gotgctl()`, plus `dwc2_ovr_init()`, `dwc2_ovr_avalid()`, `dwc2_ovr_bvalid()`.
- Role-switch callback: `dwc2_drd_role_sw_set()`.
- Lifecycle hooks: `dwc2_drd_init()`, `dwc2_drd_suspend()`, `dwc2_drd_resume()`, `dwc2_drd_exit()`.

Dependencies/integration:
- Enabled only when firmware exposes `usb-role-switch`; uses `usb_role_switch_register()` and stores the handle in `hsotg->role_sw`.
- Coordinates with common core mode forcing (`dwc2_force_mode()`), gadget connect/disconnect helpers, clock enable/disable, and interrupt masking for `CONIDSTSCHNG`.
- Uses `role_sw_default_mode` to turn `USB_ROLE_NONE` into a platform-defined host or peripheral idle role.

Risks:
- Role switching writes GOTGCTL session-valid overrides directly; incorrect sequencing can desynchronize software state from cable/PHY reality.
- The callback handles a corner case where the peripheral-only clock may be disabled before `udc_start`; this is a fragile bring-up dependency.
- Returning `-EALREADY` internally is normalized into success-like behavior via the `already` flag; callers need to understand that “no change” is not an error path here.
- Interaction with suspend/clock-gating and test mode adds statefulness beyond simple role toggling.

Study notes:
- This is the visible bridge between generic DRD policy and DWC2 hardware override bits.
- The suspend/resume helpers show that role-switch state is not fully self-restoring from hardware; software replays override state on resume.
