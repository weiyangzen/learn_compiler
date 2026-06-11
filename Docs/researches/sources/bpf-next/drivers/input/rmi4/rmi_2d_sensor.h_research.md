# Research: sources/bpf-next/drivers/input/rmi4/rmi_2d_sensor.h

Source group: `group-002028-58a223526bd9`
Grouped report: `Docs/researches/groups/group-002028-58a223526bd9_research.md`

## `sources/bpf-next/drivers/input/rmi4/rmi_2d_sensor.h`
- Purpose: public interface and data model for the shared RMI 2D sensor helpers.
- Important symbols/config: object-type enum, `struct rmi_2d_sensor_abs_object`, `struct rmi_2d_sensor`, and prototypes for OF probe, abs/rel processing, and input configuration.
- Dependencies/integration/risk: consumed by F11/F12-style function drivers; risk is mostly structural coupling, because callers must correctly initialize many fields before helper use.
