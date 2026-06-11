# Research: sources/bpf-next/include/uapi/sound/fcp.h

Source group: `group-003887-db9696886946`
Grouped report: `Docs/researches/groups/group-003887-db9696886946_research.md`

## `sources/bpf-next/include/uapi/sound/fcp.h`
- Purpose: ALSA hwdep UAPI for Focusrite Control Protocol access, exposing initialization, raw command exchange, and meter-map/label configuration for supported USB interfaces.
- Important symbols/config: explicit protocol version triplet/macros `FCP_HWDEP_*`; packed flexible-array request structs `fcp_init`, `fcp_cmd`, `fcp_meter_map`, `fcp_meter_labels`; ioctl numbers `FCP_IOCTL_PVERSION`, `FCP_IOCTL_INIT`, `FCP_IOCTL_CMD`, `FCP_IOCTL_SET_METER_MAP`, `FCP_IOCTL_SET_METER_LABELS`.
- Dependencies: `<linux/types.h>` and `<linux/ioctl.h>`.
- Integration role: near-direct userspace control channel layered over ALSA hwdep for proprietary Focusrite features not modeled by generic mixer/control UAPIs.
- Risks: the comments make initialization ordering part of the ABI contract: `INIT` is required before command/meter operations. Flexible-array payloads are overwrite-in-place for command responses, so callers must size buffers correctly. The interface is privileged and intentionally low-level.
- Study notes: unlike many older UAPI headers, this one includes strong in-file documentation. The sequence `PVERSION -> INIT -> CMD/SET_*` is the key operational model.
