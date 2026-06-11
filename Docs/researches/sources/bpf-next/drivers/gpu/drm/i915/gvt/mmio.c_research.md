# Research: sources/bpf-next/drivers/gpu/drm/i915/gvt/mmio.c

Source group: `group-001687-8ac20433e6e2`
Grouped report: `Docs/researches/groups/group-001687-8ac20433e6e2_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gvt/mmio.c`
Purpose: guest physical address to MMIO/GGTT emulation path plus virtual MMIO reset/init/cleanup.

Important symbols/configuration: `intel_vgpu_gpa_to_mmio_offset()`, `intel_vgpu_emulate_mmio_read()`, `intel_vgpu_emulate_mmio_write()`, `intel_vgpu_reset_mmio()`, `intel_vgpu_init_mmio()`. `reg_is_mmio` and `reg_is_gtt` derive dispatch from `device_info.mmio_size` and `gtt_start_offset`. Failsafe mode falls back to direct virtual register or GGTT shadow access via `failsafe_emulate_mmio_rw()`.

Dependencies/integration: dispatches MMIO accesses into `intel_vgpu_mmio_reg_rw()` from `handlers.c` and GGTT emulation helpers elsewhere. Reset loads a firmware MMIO snapshot from `gvt->firmware.mmio`, and applies extra reset fixups for GuC/BXT display PHY state.

Risks: address-space partitioning is hard-coded by device info; misconfiguration can redirect accesses to wrong paths. In non-failsafe mode, alignment/range checks are strict and errors only log generic failures. The “fallback to GPA read/write” path for non-MMIO/non-GTT accesses can blur layering and deserves attention when tracing unexpected accesses.

Study notes: this file is the runtime gatekeeper. The semantic behavior lives mostly in `handlers.c`; this file decides whether an access is MMIO, GGTT, foreign GPA, or failsafe shadow access.
