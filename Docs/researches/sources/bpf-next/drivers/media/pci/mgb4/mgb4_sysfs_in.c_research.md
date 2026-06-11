# Research: sources/bpf-next/drivers/media/pci/mgb4/mgb4_sysfs_in.c

Source group: `group-002169-b8328672e4ab`
Grouped report: `Docs/researches/groups/group-002169-b8328672e4ab_research.md`

## `sources/bpf-next/drivers/media/pci/mgb4/mgb4_sysfs_in.c`
- **Purpose/integration:** Sysfs control surface for MGB4 input devices. Exposes read-only signal status/timing fields and writable live reconfiguration knobs such as OLDI lane width, color mapping, sync gaps, VIN frequency range, FPDL3 input width, and GMSL mode/stream/FEC settings.
- **Risks/study notes:** Many stores intentionally permit live-stream reconfiguration without queue locking; comments call that out, so runtime behavior depends on hardware tolerating mid-stream changes. Some attributes cross-check FPGA register state against I2C device state and fail on mismatch, which is valuable for debugging split-brain conditions.
