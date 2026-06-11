# Research: sources/bpf-next/include/drm/amd/isp.h

Source group: `group-003714-08a9d86dd4b7`
Grouped report: `Docs/researches/groups/group-003714-08a9d86dd4b7_research.md`

## `sources/bpf-next/include/drm/amd/isp.h`
Small AMD ISP interface exposing platform data (`adev`, `asic_type`, MMIO size) and DMA-buffer/kernel-buffer allocation/free helpers. Integration role is a thin driver-facing abstraction for buffer management around an ISP block. Risks are opaque buffer-object ownership and device-specific address-space assumptions that are not documented here.
