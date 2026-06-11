# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn10/dcn10_fpu.c

Source group: `group-001398-e55c814282cf`
Grouped report: `Docs/researches/groups/group-001398-e55c814282cf_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn10/dcn10_fpu.c`
- Purpose: DCN10-specific FPU-isolated setup for DML/IP/SoC parameters. The file-level comment explains the kernel FPU containment rule: callers must enter FP protection before invoking these interfaces.
- Important symbols: global DML model structs `dcn1_0_ip` and `dcn1_0_soc`; `dcn10_resource_construct_fp()` mutates `dc->dcn_soc`, `dc->dcn_ip`, and `dc->dml` based on ASIC revision and VRAM channel count.
- Dependencies: `dc_assert_fp_enabled()` from `amdgpu_dm/dc_fpu.h`; ASIC revision helpers like `ASICREV_IS_RV1_F0`; DCN resource/header types from `dcn10_resource.h`.
- Integration role: post-construction patch step for Raven-family variants. It adjusts DPP count and DRAM clock change latency for `DCN_VERSION_1_01`, lowers urgent latency/disables DMCU for RV1 F0, and converts VRAM width into memory-channel-derived bandwidth numbers.
- Risks: mutates shared runtime objects in place; relies on ASIC revision checks and a fallback for an “old sbios bug” when channel count computes to zero; `ASSERT(dc->dcn_soc->number_of_channels < 3)` shows the code assumes only 1 or 2 channels.
- Study notes: compare these runtime patches with `dcn10_soc_defaults`/`dcn10_ip_defaults` in `dcn_calcs.c`; this file is where silicon-variant corrections are layered on top of those defaults.
