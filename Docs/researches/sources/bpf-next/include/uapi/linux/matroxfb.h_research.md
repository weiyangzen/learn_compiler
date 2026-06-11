# Research: sources/bpf-next/include/uapi/linux/matroxfb.h

Source group: `group-003874-31d26fbf6517`
Grouped report: `Docs/researches/groups/group-003874-31d26fbf6517_research.md`

## `sources/bpf-next/include/uapi/linux/matroxfb.h`
- Purpose: framebuffer/V4L2-adjacent ioctl definitions for Matrox framebuffer output routing and mode control.
- Important symbols: `struct matroxioc_output_mode`, output selectors `MATROXFB_OUTPUT_*`, mode selectors `MATROXFB_OUTPUT_MODE_*`, connection bitmasks, `MATROXFB_SET/GET_*` ioctls, `enum matroxfb_ctrl_id`.
- Dependencies/configuration: depends on V4L2 and framebuffer headers; ioctl macros oddly use `size_t` as the payload type marker, not the concrete struct type.
- Integration role: allows userspace to switch TV/monitor/DFP outputs and query routing/capabilities on Matrox hardware.
- Risks: legacy, driver-specific ABI. The use of `size_t` in ioctl encodings means code must rely on driver expectations rather than inferring from macro spelling.
- Study notes: most important split is between output mode selection and output-connection bitmasks.
