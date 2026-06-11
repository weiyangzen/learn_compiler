# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/vcn_v2_0.c

Source group: `group-001363-802e3704f391`
Grouped report: `Docs/researches/groups/group-001363-802e3704f391_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/vcn_v2_0.c`
Implements VCN 2.0 support, adding doorbells, firmware shared-memory queue flags, reset support, MMSCH-based SR-IOV startup, and internal register-offset abstractions for decode ring commands.

- Important symbols:
  internal offset constants (`mmUVD_*_INTERNAL_OFFSET`) decouple decode packet emission from MMIO register numbers; `vcn_v2_0_start`, `...start_dpg_mode`, `...stop`, `...pause_dpg_mode`, `...reset`; `vcn_v2_0_dec_ring_vm_funcs` / `...enc...`; `vcn_v2_0_start_sriov` and `vcn_v2_0_start_mmsch`.
- Dependencies/configuration:
  uses `amdgpu_vcn`, DPM, PSP SRAM update path for indirect DPG SRAM loads, firmware shared memory (`present_flag_0`, multi-queue reset flags), doorbell programming via NBIO, MM scheduler v2.0, and sysfs reset-mask helpers.
- Integration role:
  updates the VCN ring ABI to use per-instance internal register offsets and doorbell-backed write pointers; introduces scheduler-visible reset hooks and better SR-IOV guest initialization through MMSCH tables.
- Risks:
  several paths branch on SR-IOV, DPG, indirect SRAM, PSP firmware loading, and doorbell usage; decode ring test writes scratch registers directly and is skipped for SR-IOV; queue reset bits in firmware shared memory are critical ordering points.
- Study notes:
  compare decode packet emission here with v1.0: same conceptual mailbox protocol, but via internal offsets and `VCN_DEC_KMD_CMD`; SR-IOV support is materially more structured than VCE’s simpler path.
