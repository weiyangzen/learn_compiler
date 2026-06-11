# Research: sources/bpf-next/include/uapi/linux/vfio_zdev.h

Source group: `group-003884-29fdfb6698c1`
Grouped report: `Docs/researches/groups/group-003884-29fdfb6698c1_research.md`

## `sources/bpf-next/include/uapi/linux/vfio_zdev.h`
- Purpose: defines zPCI-specific VFIO device-info capabilities for s390 Z devices.
- Important symbols: capability payloads `vfio_device_info_cap_zpci_base`, `_group`, `_util`, `_pfip`; shared flag `VFIO_DEVICE_INFO_ZPCI_FLAG_REFRESH`; versioning is documented inline by “End of version N” comments.
- Dependencies/integration: depends on `linux/types.h` and `linux/vfio.h`; these structs are payloads for capability IDs declared in `vfio.h` (`VFIO_DEVICE_INFO_CAP_ZPCI_*`).
- Risks/study notes: capability payload version is implicit in header/version fields plus struct length, so parsers must use the common VFIO cap header and `argsz` rather than hard-coded full-struct reads; `util_str[]` and `pfip[]` are flexible arrays with explicit size fields.
