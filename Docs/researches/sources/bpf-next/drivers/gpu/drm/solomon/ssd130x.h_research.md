# Research: sources/bpf-next/drivers/gpu/drm/solomon/ssd130x.h

Source group: `group-001804-d18194b1c3d1`
Grouped report: `Docs/researches/groups/group-001804-d18194b1c3d1_research.md`

## `sources/bpf-next/drivers/gpu/drm/solomon/ssd130x.h`
Purpose: exported SSD130X core header. It defines family and variant enums, per-variant defaults in `ssd130x_deviceinfo`, the runtime `ssd130x_device`, control-byte constants, and probe/remove/shutdown declarations; integration role is the ABI between transport frontends and the multi-family core. Study note: the cached address-range fields and mode flags in `ssd130x_device` directly shape command emission in `ssd130x.c`.
