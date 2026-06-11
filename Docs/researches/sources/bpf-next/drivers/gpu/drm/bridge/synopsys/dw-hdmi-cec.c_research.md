# Research: sources/bpf-next/drivers/gpu/drm/bridge/synopsys/dw-hdmi-cec.c

Source group: `group-001619-5123573a3aed`
Grouped report: `Docs/researches/groups/group-001619-5123573a3aed_research.md`

## `sources/bpf-next/drivers/gpu/drm/bridge/synopsys/dw-hdmi-cec.c`
Purpose: platform CEC driver for classic DW HDMI hardware. It wraps the DW HDMI CEC register block with Linux CEC adapter APIs and notifier registration.

Important symbols/configuration:
- Register enum defines CEC control/status, TX/RX FIFOs, interrupt/mute, logical address registers.
- `struct dw_hdmi_cec`: HDMI backpointer, ops table, logical address bitmap, CEC adapter, RX/TX completion flags, notifier, saved PM register state.
- `dw_hdmi_cec_log_addr()`: programs logical addresses and broadcast enable bit.
- `dw_hdmi_cec_transmit()`: writes message bytes, sets transmit count, starts transfer with timing mode based on `signal_free_time`.
- IRQ split:
  - hardirq acknowledges status, translates TX results, copies RX bytes on `EOM`.
  - threaded irq calls `cec_transmit_attempt_done()` / `cec_received_msg()`.
- `dw_hdmi_cec_enable()`: masks/unmasks CEC interrupts and delegates block enable/disable to hardware ops.
- Probe allocates adapter, requests threaded IRQ, registers CEC notifier and adapter.

Dependencies/integration:
- Depends on `struct dw_hdmi_cec_data` and `dw_hdmi_cec_ops` callbacks supplied by the HDMI core/platform wrapper.
- Uses Linux CEC framework plus `cec-notifier` to associate with the HDMI connector/device.

Risks:
- TX `attempts` parameter is ignored; hardware always uses selected control mode without software retry handling.
- RX/TX completion uses shared flags between hardirq and thread, relying on simple ordering barriers.
- PM resume only restores address/mask/polarity registers, not a full hardware reinit.

Study notes:
- This is a thin adaptation layer around a register block; the actual DW HDMI core owns register access and hardware power gating.
