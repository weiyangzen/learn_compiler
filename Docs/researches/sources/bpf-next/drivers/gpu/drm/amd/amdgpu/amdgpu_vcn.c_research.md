# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_vcn.c

Source group: `group-001331-5709d7636169`
Grouped report: `Docs/researches/groups/group-001331-5709d7636169_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_vcn.c`
- Purpose: modern VCN support across decode, encode, unified queues, power management, firmware/BO setup, fw logging, RAS hooks, scheduler gating, sysfs/debugfs controls, and per-engine reset.
- Important symbols: `amdgpu_vcn_early_init/sw_init/sw_fini` manage per-instance firmware and BO/shared-memory setup; `amdgpu_vcn_ring_begin_use/end_use` drive power-gating and DPG pause state; `amdgpu_vcn_dec_*` and `amdgpu_vcn_enc_*` helpers build test messages and submit them; `amdgpu_vcn_reset_engine` stops schedulers, resets one instance, retests rings, and force-completes fences.
- Dependency surface: firmware loading, DMI-based quirks, PSP SRAM loading, ring/job/IB helpers, power-profile switching, delayed work, debugfs/sysfs, RAS registration/IRQ dispatch, and per-instance function pointers (`set_pg_state`, `pause_dpg_mode`, `reset`).
- Integration role: central lifecycle file for the current multimedia block. It abstracts instance-specific hardware behind per-instance ops while providing shared policy for BO layout, fw shared memory, testing, power gating, reset handling, and host-facing diagnostics.
- Risks: behavior is heavily version-dependent (`IP_VERSION(...)`, unified queue vs legacy queues, indirect SRAM quirks, per-inst firmware selection); many flows are async and stateful (`idle_work`, `total_submission_cnt`, `dpg_enc_submission_cnt`, reset mutex); debugfs schedule-mask manipulation directly toggles `ring->sched.ready`.
- Study notes: focus on three cross-cutting themes: firmware BO layout (`fw_shared`/optional logging region), queue model split (legacy dec/enc vs unified queue), and reset/power orchestration via per-instance callbacks rather than hardcoded register sequences here.
