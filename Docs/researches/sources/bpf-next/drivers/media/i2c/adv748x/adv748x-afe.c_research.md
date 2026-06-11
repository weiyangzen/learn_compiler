# Research: sources/bpf-next/drivers/media/i2c/adv748x/adv748x-afe.c

Source group: `group-002129-fccdfc6b5355`
Grouped report: `Docs/researches/groups/group-002129-fccdfc6b5355_research.md`

## `sources/bpf-next/drivers/media/i2c/adv748x/adv748x-afe.c`
- Purpose: ADV748X analog front-end/SDP subdevice implementation for composite analog input, standard detect/programming, controls, pad format reporting, and transmitter power coordination.
- Important symbols/configuration: `adv748x_afe_status()` decodes SDP RO map status into V4L2 signal/standard; `adv748x_afe_std()` translates V4L2 standard IDs to SDP values; `adv748x_afe_s_stream()` selects input then powers the linked CSI transmitter; controls expose brightness/contrast/saturation/hue and free-run test patterns.
- Dependencies/integration: depends on `adv748x.h` helper macros and shared state, especially `sdp_*` register helpers and `adv748x_tx_power()`. It integrates as one source subdevice with eight sink pads and one source pad, and propagates a fixed 14.31818 MHz pixel rate to the linked CSI transmitter.
- Risks/study notes: active format always reports interlaced field output with half-height frames; querying standard is blocked while streaming; input numbers are device-tree-port-derived rather than pure board-local abstraction; control writes always force `sdp_write(state, 0x0e, 0x00)` first, so map-selection assumptions matter.
