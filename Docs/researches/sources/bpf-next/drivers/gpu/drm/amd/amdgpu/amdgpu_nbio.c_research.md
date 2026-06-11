# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_nbio.c

Source group: `group-001326-8a67abdea769`
Grouped report: `Docs/researches/groups/group-001326-8a67abdea769_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_nbio.c`
Contains NBIO/PCIe-facing RAS registration plus PCIe replay-count helpers. `amdgpu_nbio_ras_sw_init()` registers `"pcie_bif"` as an RAS block, and `amdgpu_nbio_ras_late_init()` enables two NBIO-related IRQ sources when the block is supported.

Dependencies are RAS, IRQ refcounting, and backend `nbio.funcs`. Integration role is small but important for PCIe/BIF error reporting and telemetry. Risks/study notes: replay-count support requires both generic ASIC support and NBIO backend support, and late-init error handling tears the RAS block back down if either IRQ enable fails.
