# Research: sources/bpf-next/drivers/gpu/drm/tyr/gpu.rs

Source group: `group-001817-149085429c3c`
Grouped report: `Docs/researches/groups/group-001817-149085429c3c_research.md`

## `sources/bpf-next/drivers/gpu/drm/tyr/gpu.rs`
- Purpose: GPU identification/power helpers and userspace-visible GPU info packing.
- Key symbols: `GpuInfo`, `GpuInfo::new/log/va_bits/pa_bits`, `GpuId`, `l2_power_on`.
- Dependencies/integration: reads many MMIO registers via `regs`, populates `uapi::drm_panthor_gpu_info`, and logs detected model/features during probe.
- Risks: model table is tiny (`g610` only), so logging may show `unknown`; struct layout correctness is critical because `AsBytes` exposes it directly to userspace.
