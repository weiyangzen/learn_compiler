# Research: sources/bpf-next/drivers/staging/media/atomisp/include/linux/atomisp.h

Source group: `group-003319-cffd7cfeda81`
Grouped report: `Docs/researches/groups/group-003319-cffd7cfeda81_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/include/linux/atomisp.h`
- Purpose: large AtomISP UAPI/internal shared header defining private ioctls, control IDs, event IDs, pixel/media formats, and many configuration/statistics structures exchanged with userspace camera HALs.
- Important symbols/configuration: custom ioctls such as `ATOMISP_IOC_S_EXPOSURE`, `ATOMISP_IOC_S_PARAMETERS`, `ATOMISP_IOC_G_3A_STAT`; configuration structs like `atomisp_parm`, `atomisp_parameters`, `atomisp_exposure`, `atomisp_3a_statistics`, `atomisp_dis_statistics`; control IDs such as `V4L2_CID_RUN_MODE` and AtomISP-private V4L2 CIDs; hardware revision constants and custom media bus/pixel formats.
- Dependencies: uses V4L2 ioctl encoding/types and many `__user` pointers; sensor drivers such as OV2722 consume specific ABI pieces from here.
- Integration role: this is the contract boundary between AtomISP kernel code and userspace camera stacks. Sensor subdrivers use selected enums/ioctls, while the main ISP driver exposes the broader parameter/statistics ABI.
- Risks and study notes: structure layout is ABI-sensitive, especially those containing pointers and the explicit “keep this at the end” `per_frame_setting`; this file mixes modern and legacy concepts, so compatibility matters more than elegance; some referenced types are only declared elsewhere, so understanding full parameter plumbing requires adjacent headers not shown here.
