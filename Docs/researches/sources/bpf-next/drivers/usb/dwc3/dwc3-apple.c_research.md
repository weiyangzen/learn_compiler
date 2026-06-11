# Research: sources/bpf-next/drivers/usb/dwc3/dwc3-apple.c

Source group: `group-003410-cf2dcc4ea692`
Grouped report: `Docs/researches/groups/group-003410-cf2dcc4ea692_research.md`

## `sources/bpf-next/drivers/usb/dwc3/dwc3-apple.c`
- Purpose: Apple Silicon glue driver implementing a nonstandard bring-up/teardown sequence tied to cable events and USB role switching, with deferred first core probe and Apple-specific register programming.
- Important symbols/config: `enum dwc3_apple_state`, `dwc3_apple_init/exit`, `dwc3_apple_core_probe`, `dwc3_apple_setup_cio`, `dwc3_usb_role_switch_set/get`; vendor MMIO at `APPLE_DWC3_*` offsets and role-switch-only operation.
- Dependencies: reset control, role-switch framework, generic DWC3 core APIs, PHY mode programming, Apple-specific MMIO region named `"dwc3-apple"`, and a separate core resource named `"dwc3-core"`.
- Integration role: replaces ordinary boot-time `dwc3_core_probe` usage with a cable-driven lifecycle: keep core off until role is known, then fully tear down and reinitialize on every connect/disconnect or role change.
- Risks: highly platform-specific ordering assumptions; `dwc3_core_probe` is intentionally deferred and `skip_core_init_mode` is used, so integration depends on this glue owning mode transitions completely; repeated full teardown/reinit on every cable event is expensive but encoded as required correctness behavior.
- Study notes: the long file comment is essential design context; the state machine is small but every transition is doing real hardware sequencing, not just bookkeeping.
