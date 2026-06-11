# Research: sources/bpf-next/drivers/gpu/drm/msm/dp/dp_aux.c

Source group: `group-001717-07512fac3dca`
Grouped report: `Docs/researches/groups/group-001717-07512fac3dca_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/dp/dp_aux.c`
- Purpose: implement DRM DP AUX adapter, including native/I2C transactions, HPD control, sink workarounds for EDID reads, and IRQ completion handling.
- Important symbols: `struct msm_dp_aux_private`; hardware enable/reset/interrupt-clear helpers; `msm_dp_aux_transfer()` validates messages, runtime-resumes device, blocks transfers when detached, applies EDID segment/offset workaround, executes FIFO TX/RX, interprets error status, and resets/calibrates on failures; `msm_dp_aux_isr()` decodes AUX status bits into driver-local error enums and completes waiters; HPD helpers manage HPD enable, interrupt masks, status, and wait-for-assert.
- Dependencies: DRM DP AUX core, PHY calibration, runtime PM, DP register definitions, completion/mutex primitives.
- Integration role: transport layer for DPCD/I2C-over-AUX traffic used by panel detection, link training, EDID reads, and sink status handling.
- Risks: non-compliant EDID helper mutates `offset`/`segment` state across transactions and assumes specific address patterns; transfer path uses `pm_runtime_put_sync()` on every request, which is simple but can be expensive; `aux->native` detection is bitwise and must match DRM request encodings exactly.
- Study notes: address-only transactions are ACKed without touching hardware; external DP transfers are explicitly disabled when no sink is connected, while eDP can still use AUX.
