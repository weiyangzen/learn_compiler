# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/soc_v1_0.c

Source group: `group-001360-c62ba804c705`
Grouped report: `Docs/researches/groups/group-001360-c62ba804c705_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/soc_v1_0.c`
- Purpose: next-generation SoC common layer for GC 12.1 / MP 15.0.8 hardware, adding compute partition/XCP management on top of the usual ASIC func and doorbell setup.
- Important symbols/configuration: `soc_v1_0_query_video_codecs`, `soc_v1_0_doorbell_index_init`, `soc_v1_0_encode_ext_smn_addressing`, `soc_v1_0_asic_reset_method`, `soc_v1_0_common_early_init`, `soc_v1_0_common_ip_block`, `soc_v1_0_xcp_funcs`, `soc_v1_0_switch_partition_mode`, `soc_v1_0_init_soc_config`, and register-normalization helpers.
- Dependencies: builds on soc15 macro infrastructure, IMU/GFX/SDMA/XCP managers, `gfxhub_v12_1`, `gfx_v12_1`, `sdma_v7_1`, KFD locking, ACPI NUMA helpers behind `HAVE_ACPI_DEV_GET_FIRST_MATCH_DEV`, and runtime masks like `adev->gfx.xcc_mask`.
- Integration role: besides standard ASIC registration, this file is the visible control plane for compute partitioning: it derives supported/available partition modes, switches partitions through IMU, maps per-XCP IP resources, computes memory affinity, normalizes XCC/MID register offsets, and initializes SoC-wide XCC/SDMA topology.
- Risks: reset support is intentionally narrow; unsupported override values fall through to “invalid reset method” and `-EOPNOTSUPP`. XCP mode math is topology-sensitive and easy to break when XCC/memory partition counts change. Several stubs remain minimal (`need_reset_on_init`, clock/power gating state getters/setters).
- Study notes: this is the most architecturally interesting file in the set. Follow the flow `soc_v1_0_init_soc_config` -> `soc_v1_0_xcp_mgr_init` -> `soc_v1_0_switch_partition_mode` to understand how hardware partitioning is surfaced to the driver.
