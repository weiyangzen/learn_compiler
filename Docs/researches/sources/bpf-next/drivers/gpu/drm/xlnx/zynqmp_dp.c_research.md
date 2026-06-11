# Research: sources/bpf-next/drivers/gpu/drm/xlnx/zynqmp_dp.c

Source group: `group-001846-8a9b55e4a612`
Grouped report: `Docs/researches/groups/group-001846-8a9b55e4a612_research.md`

## `sources/bpf-next/drivers/gpu/drm/xlnx/zynqmp_dp.c`
- Purpose: full DisplayPort transmitter/bridge implementation: PHY/reset handling, AUX transactions, link configuration and training, bridge callbacks, live-layer handoff, debugfs test controls, audio N/M programming, IRQ/HPD/vblank handling, and probe/remove.
- Important symbols: `struct zynqmp_dp` centralizes AUX, bridge, work items, link/test state, PHYs, and current mode; link training pipeline is `zynqmp_dp_mode_configure()` -> `zynqmp_dp_setup()` -> `zynqmp_dp_link_train_cr()`/`_ce()` -> `zynqmp_dp_train_loop()`; AUX transport is `zynqmp_dp_aux_cmd_submit()`/`zynqmp_dp_aux_transfer()`; bridge ops implement detect, EDID read, mode validation, atomic enable/disable/check, and bus-format negotiation.
- Dependencies: DRM DP helpers, DRM bridge/atomic APIs, PHY/reset/clock/runtime PM infrastructure, the display-controller API, and subsystem/KMS hooks.
- Integration role: acts as the sink-facing DRM bridge and the interrupt/AUX owner for the whole subsystem, coordinating live-input setup and KMS scanout output.
- Risks: AUX submit waits only 2 ms per transaction and retries in software; IRQ handler checks `status` bits using `ZYNQMP_DP_INTERRUPT_SIGNAL_STATE_REPLY` and `_REPLY_TIMEOUT` names against interrupt status, which warrants careful review because the symbolic families differ; hotplug/link retraining is asynchronous and mutex-protected but state-heavy; mode-adjust logic mutates horizontal totals to satisfy hardware backporch minimum.
- Study notes: this file mixes several layers of responsibility. For code study, follow probe/init, then bridge atomic enable, then IRQ/AUX paths. Debugfs test mode exposes direct lane/rate/swing/preemphasis control and can reprogram live links.
