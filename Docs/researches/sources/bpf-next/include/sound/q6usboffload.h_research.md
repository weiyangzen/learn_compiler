# Research: sources/bpf-next/include/sound/q6usboffload.h

Source group: `group-003851-8e81d434fb02`
Grouped report: `Docs/researches/groups/group-003851-8e81d434fb02_research.md`

## `sources/bpf-next/include/sound/q6usboffload.h`
- Minimal struct describing Qualcomm DSP USB backend offload parameters.
- Important symbols: `struct q6usb_offload` with `dev`, `iommu_domain`, interrupter number, and stream ID.
- Dependencies: device and IOMMU types.
- Integration role: board/runtime glue object for USB audio offload paths into QDSP6.
- Risks/study notes: no helper APIs here; lifetime/ownership of IOMMU domain and device are external.
