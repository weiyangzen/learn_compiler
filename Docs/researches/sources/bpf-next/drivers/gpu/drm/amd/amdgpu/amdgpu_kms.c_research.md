# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_kms.c

Source group: `group-001326-8a67abdea769`
Grouped report: `Docs/researches/groups/group-001326-8a67abdea769_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_kms.c`
Contains major DRM/KMS driver entry points: device load/unload, open/postclose/release, vblank enable/disable and counter logic, large portions of `AMDGPU_INFO_*` ioctl handling, firmware info reporting, and debugfs firmware dumps. `amdgpu_hw_ip_info()` and `AMDGPU_INFO_HW_IP_COUNT` bridge userspace queries to internal IP/ring topology.

Dependencies are extensive: core device init, runtime PM, ACPI, VM/pasid management, user queue manager, display/vblank, firmware metadata, XCP partitioning, and many IP submodules. Integration role is userspace-facing orchestration. Risks/study notes: the info ioctl is a dense compatibility surface with many type-specific branches; JPEG-vs-VCN IP selection depends on whether a distinct JPEG block was registered; instance counts can be partition-aware via XCP, so callers must not assume global counts.
