# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/modes/interface/input_buf.isp.h

Source group: `group-003327-6275293009e2`
Grouped report: `Docs/researches/groups/group-003327-6275293009e2_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/modes/interface/input_buf.isp.h`
Defines input-buffer sizing/addressing constants for ISP-side continuous capture: fixed double-buffer height/line counts, extra left-padding vectors, maximum vectors per line, and fixed VMEM start address. Dependencies are `linux/math.h` and `sh_css_defs.h` for `SH_CSS_MAX_SENSOR_WIDTH` and `ISP_NWAY`. Integration role is low-level buffer geometry; risk is compile-time behavior change via `ENABLE_CONTINUOUS`.
