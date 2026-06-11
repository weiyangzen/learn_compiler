# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/resource/dcn21/dcn21_resource.c

Source group: `group-001441-e2c6525b7ab9`
Grouped report: `Docs/researches/groups/group-001441-e2c6525b7ab9_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/resource/dcn21/dcn21_resource.c`
- Purpose: DCN2.1 resource backend for Renoir-class APUs, adding pipe-fuse handling, DMUB-backed PSR/ABM fallback, and a bandwidth path that can prefer self-refresh-friendly states.
- Important symbols/config: `res_cap_rn` defines 4 pipes / 5 stream encoders / 3 DSC / 1 DWB / 16 VMIDs. `debug_defaults_drv` enables DMUB command tables, sanity checks, max-LB, USB-C PHY reset workaround, and APU-oriented defaults. `panel_config_defaults` enables PSR/ILR by default.
- Core lifecycle: `dcn21_resource_construct()` reads pipe fuses via `CC_DC_PIPE_DIS`, sets APU/display caps, creates up to five clock sources, DCCG, optional DMCU or DMUB PSR path, ABM, SMU interface, DML instance, IRQs, and only instantiates non-fused pipes while remapping them into compact logical slots.
- Bandwidth/integration role: `dcn21_fast_validate_bw()` extends the DCN20 validation flow by retrying DML with `dm_allow_self_refresh` when higher-performance p-state switching is unsupported. `dcn21_validate_bandwidth()` wraps the FPU path. `dcn21_update_bw_bounding_box()` hooks generation-specific SMU/clock data back into DML.
- Shared logic reuse: still uses DCN20 helpers for stream add/remove, DSC assignment, pipe merge/split, release, MCIF arb params, default tiling, and DSC validation; the file mainly specializes constructors, caps, DML policy, and panel/DMUB behavior.
- Dependencies: DCN21 block constructors, DML/DCN20 FPU helpers, DMUB ABM/PSR modules, VM helper, DCN20 DSC/HUBBUB/OPP helpers, and shared resource-layer utilities.
- Risks/study notes: logical pipe indices diverge from hardware instance numbers after fuse filtering, so debugging requires tracking both `i` and compacted `j`. `dcn21_patch_unknown_plane_state()` silently enables DCC/meta pitch only when the debug knob still allows DCC. IRQ teardown is again inside a pipe loop. The DMCU-vs-DMUB split is a key behavioral branch for suspend/panel features.
