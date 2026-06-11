# Research: sources/bpf-next/drivers/input/rmi4/rmi_2d_sensor.c

Source group: `group-002028-58a223526bd9`
Grouped report: `Docs/researches/groups/group-002028-58a223526bd9_research.md`

## `sources/bpf-next/drivers/input/rmi4/rmi_2d_sensor.c`
- Purpose: shared helper layer for RMI F11/F12-style 2D sensors, covering axis alignment, MT slot reporting, relative-motion reporting, input capability setup, and DT property parsing.
- Important symbols/config: `rmi_2d_sensor_abs_process()`, `rmi_2d_sensor_abs_report()`, `rmi_2d_sensor_rel_report()`, `rmi_2d_sensor_configure_input()`, and `rmi_2d_sensor_of_probe()`; alignment fields include flips, swaps, clipping, offsets, and mm-based resolution.
- Dependencies/integration/risk: depends on `rmi_driver` state, input-mt, OF helpers, and `struct rmi_2d_sensor`; integrates as reusable logic called by specific RMI function drivers rather than a standalone driver; risk areas are coordinate transformation correctness, ambiguous clipping code (`clip_*_high` presence vs bound choice), and dependence on caller-populated `tracking_pos`, `tracking_slots`, and geometry fields.
