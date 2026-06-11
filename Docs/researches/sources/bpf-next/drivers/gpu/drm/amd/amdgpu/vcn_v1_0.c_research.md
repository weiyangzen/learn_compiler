# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/vcn_v1_0.c

Source group: `group-001363-802e3704f391`
Grouped report: `Docs/researches/groups/group-001363-802e3704f391_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/vcn_v1_0.c`
Implements first-generation VCN block support: decode/encode ring setup, JPEG coupling, power/clock gating, DPG pause handling, firmware boot, secure IB validation, and IP-state dumping.

- Important symbols:
  `vcn_v1_0_early_init/sw_init/hw_init/...` wire the IP block; `vcn_v1_0_start_spg_mode` and `...start_dpg_mode` split static vs dynamic power-gating bring-up; `vcn_v1_0_ring_begin_use/end_use` coordinate power transitions; `vcn_v1_0_ring_patch_cs_in_place` validates secure submissions by locating message BO addresses in IB packets.
- Dependencies/configuration:
  depends on `amdgpu_vcn`, `jpeg_v1_0`, SOC15 UVD/VCN register headers, VM helpers, IRQ registration, DPM/powergating helpers, and firmware shared-memory structures. `vcn_reg_list_1_0` drives crash/debug register dumps.
- Integration role:
  bridges the common scheduler/ring framework to VCN 1.0’s mixed command model: decode uses PACKET0 writes into VCPU mailbox registers, encode uses simple `VCN_ENC_CMD_*` opcodes. Also coordinates JPEG and VCN power sequencing through shared idle work and a mutex workaround.
- Risks:
  long register programming sequences with mode-specific duplication; magic source IDs in interrupt dispatch; DPG pause/unpause restores ring state manually and is easy to regress; secure-submission path only validates what it can parse from visible packet pairs.
- Study notes:
  focus on three layers: IP lifecycle, ring ABI (`vcn_v1_0_dec_ring_vm_funcs` / `...enc...`), and power management; the secure BO workaround is a hardware-specific policy embedded in command parsing.
