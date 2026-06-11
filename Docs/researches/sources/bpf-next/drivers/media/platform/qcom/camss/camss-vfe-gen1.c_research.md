# Research: sources/bpf-next/drivers/media/platform/qcom/camss/camss-vfe-gen1.c

Source group: `group-002196-5d62f6ac5df9`
Grouped report: `Docs/researches/groups/group-002196-5d62f6ac5df9_research.md`

## `sources/bpf-next/drivers/media/platform/qcom/camss/camss-vfe-gen1.c`
Purpose: Gen1 VFE streaming/runtime logic for older Qualcomm CAMSS VFEs. It owns enable/disable, buffer programming, framedrop control, and ISR-side state transitions for PIX and RDI outputs.

Important symbols/configuration:
- `VFE_FRAME_DROP_UPDATES` and `VFE_NEXT_SOF_MS` shape framedrop register sequencing and disable-time waits.
- `vfe_gen1_enable()`, `vfe_gen1_disable()`, `vfe_gen1_halt()` are the public control points.
- `vfe_enable_output()` and `vfe_disable_output()` implement the hardware sequence around `wm_enable`, `reg_update`, CAMIF/xbar/module config, and IRQ enablement.
- Buffer/state helpers (`vfe_output_init_addrs`, `vfe_output_frame_drop`, `vfe_buf_update_wm_on_*`) encode the Gen1 ping/pong DMA model and `VFE_OUTPUT_*` state machine.
- ISR handlers (`vfe_isr_sof`, `vfe_isr_reg_update`, `vfe_isr_wm_done`, `vfe_isr_halt_ack`) complete waiters and recycle buffers.
- `vfe_word_per_line()` only handles a small set of YUV/NV formats.

Dependencies:
- Heavy use of `struct vfe_hw_ops_gen1` via `vfe->ops_gen1`, plus generic `vfe->res->hw_ops->reg_update*`.
- Uses vb2 completion APIs, `camss_find_sensor_pad()`, `v4l2_subdev_call(... g_skip_frames ...)`, and shared queue helpers from `camss-vfe.c`.

Integration role:
- This is the Gen1 implementation plugged into generic VFE plumbing through `vfe_isr_ops_gen1` and `vfe_video_ops_gen1`.
- It bridges V4L2 buffer flow to Gen1-specific WM/CAMIF hardware programming.

Risks:
- State machine is delicate: `VFE_OUTPUT_SINGLE/CONTINUOUS/STOPPING/IDLE` transitions depend on ISR ordering and pending-buffer availability.
- Disable path waits for SOF and reg-update with timeouts but continues after logging, so partial shutdown may still proceed.
- `vfe_isr_wm_done()` contains `if (output->gen1.active_buf == active_index && 0)`, effectively disabling a mismatch check; this looks like intentionally dead validation.
- `vfe_word_per_line()` silently returns 0 for unsupported formats.

Study notes:
- Read enable/disable flow together with ISR callbacks; Gen1 correctness depends on completion handshakes.
- PIX and non-PIX paths diverge significantly: PIX configures module/camif/demux/scale/crop/clamp/xbar, RDI configures one WM directly.
- Framedrop programming is used not just for frame skipping from sensors but also as part of buffer availability control.
