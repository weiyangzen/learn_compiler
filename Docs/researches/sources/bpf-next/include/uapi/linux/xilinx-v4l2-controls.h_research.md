# Research: sources/bpf-next/include/uapi/linux/xilinx-v4l2-controls.h

Source group: `group-003885-f8826b20d7ae`
Grouped report: `Docs/researches/groups/group-003885-f8826b20d7ae_research.md`

## `sources/bpf-next/include/uapi/linux/xilinx-v4l2-controls.h`
Purpose: vendor V4L2 control ID definitions for Xilinx video IP blocks, especially the test pattern generator. Important symbols are `V4L2_CID_XILINX_BASE`, `V4L2_CID_XILINX_TPG`, and many TPG-specific control IDs for motion, box, zplate, noise, crosshairs, etc. Depends on `linux/v4l2-controls.h`; integration role is userspace control enumeration for media drivers. Risk/study note: control IDs are flat numeric ABI; this file contains no struct schema.
