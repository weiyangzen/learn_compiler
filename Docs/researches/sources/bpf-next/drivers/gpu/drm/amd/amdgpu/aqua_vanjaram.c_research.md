# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/aqua_vanjaram.c

Source group: `group-001333-1ecd298d0a0d`
Grouped report: `Docs/researches/groups/group-001333-1ecd298d0a0d_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/aqua_vanjaram.c`
- Provides Aqua Vanjaram SoC-specific setup for doorbells, AID/instance discovery, XCP partition logic, memory-partition mapping, IP map initialization, and several register-state dump formats.
- Important symbols are `aqua_vanjaram_xcp_funcs`, `aqua_vanjaram_init_soc_config()`, `aqua_vanjaram_switch_partition_mode()`, `aqua_vanjaram_get_xcp_res_info()`, and the `aqua_vanjaram_read_*_state()` helpers for PCIE/XGMI/WAFL/USR register capture. Dependencies include gfxhub/gfx/sdma XCP function tables, ACPI NUMA queries, GMC partition hooks, `amdgpu_reg_state` layout structs, and SMN access helpers.
- Integration role: ASIC backend plugged into the generic XCP manager and register-state infrastructure. Risks/study notes: VCN XCP IP funcs are explicitly left TODO; several dump builders publish fixed `num_instances` maxima rather than discovered counts, so consumers must trust instance headers rather than assume all records are populated.
