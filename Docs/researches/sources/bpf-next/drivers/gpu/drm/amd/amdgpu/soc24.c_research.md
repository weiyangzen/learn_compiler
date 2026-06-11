# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/soc24.c

Source group: `group-001360-c62ba804c705`
Grouped report: `Docs/researches/groups/group-001360-c62ba804c705_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/soc24.c`
- Purpose: common SoC support for SOC24/GFX12.0 devices, structurally close to SOC21 with updated IP versions and a narrower feature set.
- Important symbols/configuration: `soc24_query_video_codecs`, `soc24_asic_reset_method`, `soc24_need_reset_on_init`, `soc24_init_doorbell_index`, `soc24_update_umd_stable_pstate`, `soc24_common_early_init`, and `soc24_common_ip_block`.
- Dependencies: generated GFX12/MP14 headers, `soc15_common.h` register macros, NBIO/HDP/DF/LSDMA function tables, `mxgpu_nv` mailbox helpers.
- Integration role: sets ASIC funcs, assigns CG/PG flags by GC IP version, exposes VCN 5.0.0 decode/encode capabilities, initializes doorbells and common MMIO/doorbell lifecycle, and hooks simple reset logic.
- Risks: `soc24_get_pcie_replay_count` is a dummy zero-return implementation, so telemetry consumers may get misleading data. No `read_disabled_bios` hook is provided in `soc24_asic_funcs`, unlike older families. ASPM programming skips APUs explicitly, which is a family-specific policy difference.
- Study notes: compare this against soc21 to see how new generations reuse the same scaffolding with mostly version tables and small policy changes.
