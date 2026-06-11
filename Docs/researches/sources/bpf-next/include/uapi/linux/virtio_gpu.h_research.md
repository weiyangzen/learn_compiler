# Research: sources/bpf-next/include/uapi/linux/virtio_gpu.h

Source group: `group-003884-29fdfb6698c1`
Grouped report: `Docs/researches/groups/group-003884-29fdfb6698c1_research.md`

## `sources/bpf-next/include/uapi/linux/virtio_gpu.h`
- Purpose: virtio GPU device ABI for 2D, 3D/virgl, cursor, EDID, UUID, blob, and shared-memory resource operations.
- Important symbols/configuration: feature bits `VIRTIO_GPU_F_*`; command/response enum `virtio_gpu_ctrl_type`; common header `virtio_gpu_ctrl_hdr`; 2D structs (`resource_create_2d`, `set_scanout`, `transfer_to_host_2d`), 3D/context structs, capset queries, blob resource structs, config `virtio_gpu_config`, and format enum `virtio_gpu_formats`.
- Dependencies/integration: depends only on `linux/types.h` in this snippet; integrates with virtqueues and shared-memory IDs (`VIRTIO_GPU_SHM_ID_HOST_VISIBLE`) and optionally virgl/venus/gfxstream capsets.
- Risks/study notes: many commands are fence-aware via `VIRTIO_GPU_FLAG_FENCE`; blob and capset paths are feature-gated and use variable-length trailing data, so correct negotiation and buffer sizing are essential.
