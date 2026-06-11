# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/oss/oss_3_0_1_d.h

Source group: `group-001514-f3491ca3d442`
Grouped report: `Docs/researches/groups/group-001514-f3491ca3d442_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/oss/oss_3_0_1_d.h`
- Purpose: generated register-address header for OSS 3.0.1 hardware blocks. It exposes MMIO register offsets as `#define mm...` constants and contains no executable logic.
- Important symbols/configuration: registers are grouped by subsystem and instance, notably interrupt handler (`mmIH_*`), semaphore/virtualization (`mmSEM_*`), system register bus manager (`mmSRBM_*`), two SDMA engines with per-ring register banks (`mmSDMA0_*`, `mmSDMA1_*`, including `GFX`, `RLC0`, `RLC1` subcontexts), and host data path (`mmHDP_*`, `mmHDP_XDP_*`). The naming pattern distinguishes engine instance, queue/context, and register role such as `RB_*`, `IB_*`, `DOORBELL`, `VM_*`, `PERF*`, `*_STATUS`, `*_VERSION`.
- Dependencies: standalone C preprocessor header with only an include guard. It is structurally paired with companion enum/bitfield headers for semantic interpretation; this file provides addresses only, not field layouts.
- Integration role: this is the address map that low-level AMD DRM code would use to issue reads/writes to OSS 3.0.1 registers. The repeated SDMA layouts show that driver code can share programming patterns across engine instances while swapping base symbol names.
- Risks: all values are untyped macros, so misuse is easy; there is no compile-time protection against mixing blocks or instances. Large repetitive regions increase copy/paste and maintenance risk. Several register families imply virtualization, doorbell, VM, perf, and power-gating control, which are sensitive to wrong offsets.
- Study notes: read this by subsystem rather than linearly. Start with `IH`, `SRBM`, `SDMA0/1`, and `HDP`; within each block, map ring-buffer registers (`RB_*`, `IB_*`, `RPTR/WPTR`) separately from control/status/perf registers. The repeating `SDMA0`/`SDMA1` and `GFX`/`RLC0`/`RLC1` layouts are the main reuse pattern.
