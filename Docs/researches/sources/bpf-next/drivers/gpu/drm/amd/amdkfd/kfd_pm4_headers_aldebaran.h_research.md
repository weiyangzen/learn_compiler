# Research: sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_pm4_headers_aldebaran.h

Source group: `group-001372-9a2eba4bce53`
Grouped report: `Docs/researches/groups/group-001372-9a2eba4bce53_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_pm4_headers_aldebaran.h`
- Purpose: Aldebaran-specific extension of MAP_PROCESS packet layout.
- Important symbols/configuration: `struct pm4_mes_map_process_aldebaran` adds `single_memops`, `tmz`, `spi_gdbg_per_vmid_cntl`, `tcp_watch_cntl[4]`, and completion-signal fields around the AI-era base layout.
- Dependencies: relies on the shared `PM4_MES_TYPE_3_HEADER` definition and is consumed by `pm_map_process_aldebaran`.
- Integration role: enables per-debug-VMID/watchpoint programming when building map-process packets for Aldebaran-class hardware.
- Risks: fixed `tcp_watch_cntl[4]` array means software and hardware/device-info watchpoint counts must stay aligned; debug fields directly encode runtime debugger state into scheduler packets.
- Study notes: this file is intentionally narrow; almost all non-MAP_PROCESS packets still reuse the generic v9 definitions.
