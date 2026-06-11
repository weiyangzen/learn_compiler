# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/vcn_v3_0.c

Source group: `group-001364-70d5352197e9`
Grouped report: `Docs/researches/groups/group-001364-70d5352197e9_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/vcn_v3_0.c`
- Purpose: full VCN 3.0 backend for AMDGPU, covering early/sw/hw init, firmware resume/suspend, decode and encode ring setup, SR-IOV MMSCH boot, interrupt handling, clock/power gating, DPG pause/resume, and instance reset.
- Important symbols/configuration: `vcn_reg_list_3_0` drives register-dump support; `DEC_SW_RING_ENABLED` selects between VM decode ring and software decode ring; `vcn_v3_0_start/stop/start_dpg_mode/start_sriov` are the core lifecycle paths; `vcn_v3_0_dec_ring_vm_funcs`, `vcn_v3_0_dec_sw_ring_vm_funcs`, and `vcn_v3_0_enc_ring_vm_funcs` define the command ABI seen by schedulers; `vcn_v3_0_limit_sched` and `vcn_v3_0_dec_msg` force unsupported codecs off secondary VCN instances.
- Dependencies: heavy use of `amdgpu_vcn_*`, `amdgpu_ring_*`, IRQ registration, SOC15 register macros, `mmsch_v3_0` command builders, and v2.0 emit helpers for actual IB/fence/vm-flush packet generation. It also depends on firmware-shared memory layouts and per-IP-version conditionals like `IP_VERSION(3,0,33)`.
- Integration role: exported through `vcn_v3_0_ip_block` and `vcn_v3_0_ip_funcs`; each instance gets ring funcs, IRQ funcs, power-gate callbacks, firmware metadata, and optional DPG/SR-IOV support before AMDGPU scheduler use.
- Risks: this file is highly stateful and register-order dependent; failures in wait loops (`SOC15_WAIT_ON_RREG`, VCPU boot polling, MMSCH mailbox timeouts) can strand the block mid-transition. The codec-routing logic rewrites scheduler placement based on parsed message buffers, so malformed BO contents or parsing drift would affect job placement. There is also a lot of duplicated start/stop logic between normal, DPG, and SR-IOV paths, which raises divergence risk.
- Study notes: focus first on `*_early_init -> *_sw_init -> *_hw_init`, then on `start/stop`, then on ring funcs and `patch_cs_in_place`; the file’s real design center is “decode ring + up to two encode rings per VCN instance, with special handling for harvested instances and AV1-capable routing.”
