# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/sh_css_defs.h

Source group: `group-003331-63423a627ec2`
Grouped report: `Docs/researches/groups/group-003331-63423a627ec2_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/sh_css_defs.h`
Central constants/macro contract shared by host code and ISP firmware: fixed-point shifts, Bayer/YUV bit depths, BDS factor encodings, pipe-version preprocessor aliases, sensor/grid/table limits, and sizing formulas for shading, morphing, 3A, VF, and internal widths. Dependencies are `linux/math.h` and `isp.h`; the main risk is ABI drift because several comments explicitly require these macros to stay synchronized with public enums/firmware logic and many rules must remain macros, not runtime code.
