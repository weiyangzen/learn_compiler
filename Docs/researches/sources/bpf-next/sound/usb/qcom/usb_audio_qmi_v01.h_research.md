# Research: sources/bpf-next/sound/usb/qcom/usb_audio_qmi_v01.h

Source group: `group-004409-0edafe7e88b1`
Grouped report: `Docs/researches/groups/group-004409-0edafe7e88b1_research.md`

## `sources/bpf-next/sound/usb/qcom/usb_audio_qmi_v01.h`
- Purpose: protocol header for the Qualcomm USB-audio QMI service.
- Key pieces: service/message IDs, wire structs for memory and USB descriptors, enums for stream status/device indication/speed, request/response/indication payload structs, and declared max message lengths plus exported `qmi_elem_info` tables.
- Dependencies/integration: shared contract between QMI marshalling code and the offload control logic. The response struct includes xHCI memory handoff info, USB descriptors, and controller/interrupter metadata needed by the DSP.
- Risks/study notes: this is ABI surface, not internal-only structure. Changes to enum values, struct layout, or message-length constants are externally visible and must stay synchronized with the corresponding `.c` element-info tables and remote client expectations.
