# Research: sources/bpf-next/sound/soc/sof/imx/imx-common.c

Source group: `group-004387-aae7c4141c5b`
Grouped report: `Docs/researches/groups/group-004387-aae7c4141c5b_research.md`

## `sources/bpf-next/sound/soc/sof/imx/imx-common.c`
- Purpose: shared i.MX SOF backend for IPC transport, mailbox/panic dumping, power-management helpers, memory mapping, and common probe/remove logic.
- Important symbols: `imx8_get_registers()`, `imx8_dump()`, `imx_send_msg()`, `imx_probe()`, `sof_imx_ops`.
- Dependencies: NXP DSP IPC framework, clocks, PM domains, reserved memory, Xtensa panic format, SOF mailbox/block helpers.
- Integration role: registers the `"imx-dsp"` IPC device, maps memory regions from resources/reserved memory, wires common SOF ops, and delegates chip-specific core control through `imx_chip_ops`.
- Risks/study notes: `imx_get_window_offset()` returns a single chip-wide offset, not per-window IDs; request/reply handling uses external `imx_dsp_ipc` callbacks rather than SOF IRQ code.
