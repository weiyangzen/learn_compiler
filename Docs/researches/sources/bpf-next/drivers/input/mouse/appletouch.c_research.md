# Research: sources/bpf-next/drivers/input/mouse/appletouch.c

Source group: `group-002025-f01c4201f527`
Grouped report: `Docs/researches/groups/group-002025-f01c4201f527_research.md`

## `sources/bpf-next/drivers/input/mouse/appletouch.c`
- Purpose: USB driver for older Apple touchpads (Fountain/Geyser generations), converting raw sensor matrices into single-pointer absolute events with coarse finger-count reporting.
- Important symbols/configuration: `struct atp_info` describes per-generation sensor geometry, transfer length, callback, and fuzz; `atp_table[]` binds specific Apple USB product IDs; module params `threshold` and `debug`; `atp_geyser_init()` switches newer devices into raw-sensor report mode; `atp_complete_geyser_1_2()` and `_3_4()` are the main URB parsers.
- Dependencies: USB input stack, interrupt URBs, workqueue reinit path, and input ABS/KEY reporting. The driver uses generation-specific data reordering and a smoothing pipeline in `atp_calculate_abs()`.
- Integration role: Probe allocates one input device and one interrupt URB, then reports `ABS_X/Y`, `ABS_PRESSURE`, `BTN_TOUCH`, `BTN_LEFT`, and `BTN_TOOL_*TAP`. Suspend/resume/reset-resume re-submit or recover the URB and mode switch.
- Risks: The touch model is heuristic, not true MT; finger counting is inferred from sensor “humps,” so edge cases are expected. Geyser 3/4 devices require periodic reinitialization after idle to stop packet floods, which is a strong sign of device-specific behavioral fragility.
- Study notes: Focus on `atp_info` geometry, the sensor reordering logic, then `atp_calculate_abs()` smoothing/centroid math; that is the core algorithmic value of the file.
