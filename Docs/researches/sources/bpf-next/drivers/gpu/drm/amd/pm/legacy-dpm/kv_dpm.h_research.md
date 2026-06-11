# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/legacy-dpm/kv_dpm.h

Source group: `group-001582-726c86ad7e64`
Grouped report: `Docs/researches/groups/group-001582-726c86ad7e64_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/legacy-dpm/kv_dpm.h`
- Purpose: private KV DPM header defining constants, per-platform mapping tables, power-state structures, and the `kv_power_info` scratch/state object used by `kv_dpm.c`.
- Important symbols/configuration: `SUMO_MAX_HARDWARE_POWERLEVELS`, `SUMO_MAX_NUMBER_VOLTAGES`, `KV_NUM_NBPSTATES`, `KV_TEMP_RANGE_{MIN,MAX}` constrain table sizes and thermal behavior; `kv_pl` and `kv_ps` model parsed/adjusted power states; `kv_sys_info` stores AtomBIOS-integrated system info; `kv_power_info` holds feature caps, SMU table images, boot/current/requested states, and gating state.
- Dependencies: includes `smu7_fusion.h` for SMU table layouts and `ppsmc.h` for message enums; depends on core AMDGPU types like `struct amdgpu_device` and `struct amdgpu_ps`.
- Integration role: shared contract between the high-level KV DPM logic and the low-level SMC transport helpers. It also publishes the `amdgpu_kv_*` helpers implemented in `kv_smc.c`.
- Risks: structure layout is central to correctness, especially arrays mirroring SMU table sizes; size mismatches against firmware expectations would be catastrophic. The header also bakes in several platform limits that must stay aligned with firmware and BIOS assumptions.
- Study notes: `kv_power_info` is the main object to understand; it ties together firmware offsets, runtime caps, table images, and current/requested policy state.
