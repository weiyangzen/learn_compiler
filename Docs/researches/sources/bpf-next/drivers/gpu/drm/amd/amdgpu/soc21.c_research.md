# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/soc21.c

Source group: `group-001360-c62ba804c705`
Grouped report: `Docs/researches/groups/group-001360-c62ba804c705_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/soc21.c`
- Purpose: common SoC support for SOC21/GFX11 devices, analogous to `soc15.c` but simplified for newer hardware families and newer VCN layouts.
- Important symbols/configuration: `soc21_query_video_codecs`, `soc21_asic_reset_method`, `soc21_init_doorbell_index`, `soc21_update_umd_stable_pstate`, `soc21_common_early_init`, `soc21_common_late_init`, and `soc21_common_ip_block`.
- Dependencies: uses `soc15.h` and `soc15_common.h` macro infrastructure, generated GFX11/MP13 headers, `mxgpu_nv` SR-IOV mailbox helpers, and device function tables for NBIO/HDP/LSDMA.
- Integration role: selects ASIC funcs and feature flags by GC IP version, initializes register accessors, configures doorbell numbering, exposes video codec capability variants including SR-IOV-host-updatable tables, and wires common hw/suspend/resume operations.
- Risks: many decisions depend on harvest config and SR-IOV AV1 support; exposing the wrong codec table is easy. Reset policy is hard-coded by MP1 version and does not support PCI reset selection in the override gate even though `soc21_asic_reset` handles it.
- Study notes: compared with soc15, this file removes some legacy helpers and shifts more policy into newer IP blocks. The mutable SR-IOV codec arrays are notable because the host can rewrite guest-visible capabilities in `late_init`.
