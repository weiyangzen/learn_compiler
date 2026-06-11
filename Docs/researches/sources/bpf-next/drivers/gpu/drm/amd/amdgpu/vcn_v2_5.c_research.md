# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/vcn_v2_5.c

Source group: `group-001363-802e3704f391`
Grouped report: `Docs/researches/groups/group-001363-802e3704f391_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/vcn_v2_5.c`
Implements VCN 2.5/2.6 multi-instance support, per-instance ring/power management, SR-IOV MMSCH initialization across engines, idle-driven power policy, and VCN 2.6 RAS poison handling.

- Important symbols:
  `vcn_v2_5_early_init/sw_init/hw_init/...`; `vcn_v2_5_start/stop`, DPG variants, `vcn_v2_5_ring_begin_use/end_use`; `vcn_v2_5_set_dec_ring_funcs` / `...enc...`; `vcn_v2_6_query_poison_status` and `vcn_v2_6_ras_hw_ops`; exported IP blocks `vcn_v2_5_ip_block` and `vcn_v2_6_ip_block`.
- Dependencies/configuration:
  depends on common VCN code, reused VCN 2.0 emitters, per-instance register access via `SOC15_REG_OFFSET(VCN, i, ...)`, RAS support, multi-instance IRQ client IDs, firmware shared `multi_queue` flags, sysfs reset-mask helpers, and optional SR-IOV MM tables.
- Integration role:
  scales VCN management from one instance to up to two hardware instances, tracks harvested units, sets per-instance doorbells/VM hubs, and centralizes idle-time power collapse across all instances. VCN 2.6 piggybacks this implementation with extra RAS enable/query logic.
- Risks:
  high branching complexity: harvested instances, SR-IOV guests, DPG, emulation mode, multi-instance client IDs, and RAS-capable v2.6 behavior. There is visible reuse of v2.0 emit helpers inside v2.5 ring tables, so command compatibility assumptions matter. Idle/power logic spans atomics, delayed work, and per-instance pause state.
- Study notes:
  key architectural shift is instance-awareness: `ring->me` becomes the VCN instance selector, not just a ring bank index. Also note the layering: command emit ABI mostly reused from v2.0, while lifecycle/power/RAS logic is generation-specific.
