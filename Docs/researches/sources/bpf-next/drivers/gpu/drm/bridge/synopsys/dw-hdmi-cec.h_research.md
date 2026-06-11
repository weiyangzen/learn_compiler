# Research: sources/bpf-next/drivers/gpu/drm/bridge/synopsys/dw-hdmi-cec.h

Source group: `group-001619-5123573a3aed`
Grouped report: `Docs/researches/groups/group-001619-5123573a3aed_research.md`

## `sources/bpf-next/drivers/gpu/drm/bridge/synopsys/dw-hdmi-cec.h`
Purpose: shared header for the classic DW HDMI CEC helper driver.

Important symbols/configuration:
- `struct dw_hdmi_cec_ops`: register access and enable/disable hooks implemented by the parent HDMI core.
- `struct dw_hdmi_cec_data`: platform data bundle carrying HDMI handle, ops, and IRQ.

Dependencies/integration:
- Consumed by `dw-hdmi-cec.c`.
- Provides the minimal ABI surface between the standalone platform CEC driver and DW HDMI core.

Risks:
- Header-level coupling is tight: callback semantics must match the CEC driver’s assumptions about register width and power state.

Study notes:
- The separation mirrors the audio helpers: small shared contract, standalone subdriver implementation.
