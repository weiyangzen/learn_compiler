# Research: sources/bpf-next/include/uapi/drm/amdxdna_accel.h

Source group: `group-003861-d2fcad428693`
Grouped report: `Docs/researches/groups/group-003861-d2fcad428693_research.md`

## `sources/bpf-next/include/uapi/drm/amdxdna_accel.h`
Purpose: public DRM UAPI for AMD XDNA/NPU acceleration: hardware contexts, BOs, command execution, telemetry, and state/configuration queries.

- Important symbols/config: invalid-handle sentinels; QoS priorities `AMDXDNA_QOS_*`; ioctl id enum `DRM_AMDXDNA_*`; QoS struct; HW context create/destroy/config structs; CU config payloads with `__counted_by`; BO types `AMDXDNA_BO_*`; VA table structs; BO create/info/sync structs; command types `AMDXDNA_CMD_*`; rich query structs for AIE metadata, clocks, sensors, HW contexts, firmware, telemetry; array query API `amdxdna_drm_get_array`; set-state params `DRM_AMDXDNA_SET_*`; final `DRM_IOCTL_AMDXDNA_*` definitions.
- Dependencies: `linux/stddef.h`, `drm.h`; DRM ioctl macros; Linux integer types.
- Integration role: contract for userspace runtimes controlling AMD XDNA hardware resources, memory, execution queues, diagnostics, and power/preemption state.
- Risks: many pointers are opaque `__u64` userspace addresses; multiple query/set calls multiplex parameter-specific payloads into one ioctl, so caller/kernel must agree on `param`-to-struct mapping. Extensive MBZ padding fields imply strict validation.
- Study notes: API design is heavily “typed union by param enum”; review each `param` namespace before decoding any payload.
