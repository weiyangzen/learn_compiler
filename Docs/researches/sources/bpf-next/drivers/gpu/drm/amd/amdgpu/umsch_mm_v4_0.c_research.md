# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/umsch_mm_v4_0.c

Source group: `group-001361-7c813125bbe8`
Grouped report: `Docs/researches/groups/group-001361-7c813125bbe8_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/umsch_mm_v4_0.c`
Purpose: UMSCH-MM v4.0 firmware/bootstrap and scheduler command backend for multimedia engines (VCN/VPE). It loads microcode, configures the scheduler ring and doorbells, and emits scheduler API packets for resource setup and queue management.

Important symbols/configuration: `umsch_mm_v4_0_load_microcode()` is the central boot path, allocating ucode/data BOs, programming MES/VCN instruction/data bases, optionally powering ONO0 for VCN >= 4.0.5, and waiting for `regVCN_MES_MSTATUS_LO == 0xAAAAAAAA`. `umsch_mm_v4_0_aggregated_doorbell_init()` configures per-priority aggregated doorbells. `umsch_mm_v4_0_ring_start/stop()` program RB base/size and doorbell enable. Scheduler API emission happens through `umsch_mm_v4_0_set_hw_resources()`, `umsch_mm_v4_0_add_queue()`, and `umsch_mm_v4_0_remove_queue()` using `UMSCHAPI__*` packet unions and fence-based completion.

Dependencies/integration: depends on core amdgpu device/ring infrastructure, `amdgpu_umsch_mm` helpers for BO allocation, packet submission, fence querying, and PSP-assisted firmware load, plus generated VCN register headers and `umsch_mm_4_0_api_def.h` ABI structures. It also uses NBIO doorbell-range programming and VPE collaboration state.

Integration role: this is the concrete function-table implementation installed by `umsch_mm_v4_0_set_funcs()`, enabling a generic UMSCH-MM layer to operate against VCN 4.0 hardware.

Risks: firmware boot is register-order sensitive; any wrong base, mask, or reset bit prevents scheduler bring-up. The code mixes raw register programming with firmware-load-mode conditionals (`AMDGPU_FW_LOAD_PSP`), so both paths must stay in sync. Queue/resource packets are ABI-bound to firmware definitions; struct/layout drift would break scheduling. Power sequencing around `UVD_IPX_DLDO_*` is only enabled for newer VCN IPs.

Study notes: analyze this file in three phases: microcode boot, ring/doorbell setup, then command ABI submission. The fence-driven API status fields are the key pattern for all scheduler commands.
