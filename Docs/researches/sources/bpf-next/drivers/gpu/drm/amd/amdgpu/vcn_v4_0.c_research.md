# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/vcn_v4_0.c

Source group: `group-001364-70d5352197e9`
Grouped report: `Docs/researches/groups/group-001364-70d5352197e9_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/vcn_v4_0.c`
- Purpose: VCN 4.0 backend, updated from v3.x around a unified ring model: one encode ring is reused as the combined queue, with matching firmware-shared layout, DPG control, SR-IOV MMSCH init, scheduler patching, and VCN RAS poison support.
- Important symbols/configuration: `vcn_v4_0_fw_shared_init` sets unified-queue firmware flags; `vcn_v4_0_unified_ring_vm_funcs` defines the unified ring ABI and adds `extra_bytes` for ring metadata; `vcn_v4_0_ring_patch_cs_in_place` parses IB parameters to pin AV1 decode/encode to instance 0; `VCN_HARVEST_MMSCH` and SR-IOV harvest handling influence which instances are usable.
- Dependencies: same AMDGPU/SOC15 infrastructure as v3.0 plus `mmsch_v4_0`, VCN4 firmware-shared structs, poison IRQ/RAS helpers, and v2.0 emit helpers reused for unified-ring packet emission.
- Integration role: exports `vcn_v4_0_ip_block`; installs unified ring funcs, normal IRQ funcs, optional RAS IRQ funcs, and per-instance `set_pg_state`. It is the bridge between userspace submissions and VCN4 firmware/register programming.
- Risks: `vcn_v4_0_stop()` computes `r` through multiple waits but always returns `0`, so stop failures are silently discarded. Firmware size handling differs between `mc_resume` (firmware header `ucode_size_bytes + 8`) and SR-IOV table setup (`fw->size + 4`), which is a visible consistency risk. The scheduler rewrite path depends on in-IB parameter parsing and may be brittle if packet formats change.
- Study notes: compare this file against v3.0 primarily on three axes: unified queue instead of separate dec/enc rings, stronger firmware-shared contract, and RAS/poison integration.
