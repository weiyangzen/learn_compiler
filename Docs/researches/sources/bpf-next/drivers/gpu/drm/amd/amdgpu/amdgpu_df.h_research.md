# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_df.h

Source group: `group-001322-62584e35749c`
Grouped report: `Docs/researches/groups/group-001322-62584e35749c_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_df.h`

Purpose: small interface header for the AMDGPU Data Fabric abstraction. It defines the per-device DF function table and the `amdgpu_df` container embedded elsewhere in the driver.

Important symbols/configuration:
- `struct amdgpu_df_hash_status`: three booleans, `hash_64k`, `hash_2m`, `hash_1g`, likely recording page-size-related hash support/state.
- `struct amdgpu_df_funcs`: callback table for DF lifecycle and services:
  - lifecycle: `sw_init`, `sw_fini`, `hw_init`
  - broadcast control: `enable_broadcast_mode`
  - topology/query: `get_fb_channel_number`, `get_hbm_channel_number`
  - power/clock gating: `update_medium_grain_clock_gating`, `get_clockgating_state`
  - ECC/RAS-related control: `enable_ecc_force_par_wr_rmw`, `query_ras_poison_mode`
  - performance counters: `pmc_start`, `pmc_stop`, `pmc_get_count`
  - FICA register accessors: `get_fica`, `set_fica`
- `struct amdgpu_df`: bundles `hash_status` plus the chosen implementation `funcs`.

Dependencies:
- Relies on `struct amdgpu_device` being declared elsewhere.
- Uses kernel scalar types and `bool`; this is an internal driver header, not a userspace ABI header.

Integration role:
- This is a contract layer between generic AMDGPU code and ASIC-family-specific DF implementations. Any code using `adev->df.funcs` can remain family-agnostic while delegating clock-gating, ECC, PMC, and fabric register operations to the right backend.

Risks:
- Function-pointer interface has no visible default stubs here; callers must null-check optional ops consistently.
- `pmc_*` and `FICA` hooks expose low-level hardware control/counting surfaces; misuse in callers can lead to ASIC-specific breakage that the type system will not catch.
- `hash_status` is just cached state in this header; correctness depends entirely on implementation code not shown here.

Study notes:
- Treat this header as an internal vtable definition. The real behavior is in per-ASIC DF implementation files, but this header tells you exactly which DF capabilities the rest of AMDGPU expects to exist.
- The most important signals for cross-file reading are the callback names: they reveal DF involvement in clock gating, ECC/RAS poison mode, channel topology, and low-level performance monitoring.
