# Research: sources/bpf-next/drivers/gpu/drm/amd/include/amdgpu_reg_state.h

Source group: `group-001452-c9f29e5cf6e7`
Grouped report: `Docs/researches/groups/group-001452-c9f29e5cf6e7_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/amdgpu_reg_state.h`
Purpose: schema for exporting ASIC register state snapshots, especially via sysfs, with typed payloads for XGMI, WAFL, PCIe, and user-defined register groups.

Important symbols/configuration: `enum amdgpu_reg_state` defines state families; `enum amdgpu_sysfs_reg_offset` partitions sysfs-visible ranges in 0x1000 steps. Common headers are `amdgpu_reg_state_header` and `amdgpu_reg_inst_header`. Payload structs use flexible arrays of `amdgpu_smn_reg_data`, with PCIe snapshots also carrying PCI config/error fields. `amdgpu_reginst_size()` computes the storage needed for repeated instance payloads. Helper macros dispatch through `adev->asic_funcs->get_reg_state`.

Dependencies: external `struct amdgpu_device`, `size_t`, and `adev->asic_funcs->get_reg_state` definition elsewhere.

Integration role: ABI-like internal format for collecting and exposing per-instance register dumps. The sysfs init/fini declarations suggest a user-visible debugging interface backed by these layouts.

Risks: all major payload structs use flexible arrays, so allocation size must be computed correctly by callers. The support macro returns `1/0` based only on function-pointer presence, not on specific state-type support. The macros assume `adev->asic_funcs` layout is stable.

Study notes: the schema separates “which state family is this?” from “how many instances and SMN registers does each instance contain?”, making it extensible without changing the transport pattern.
