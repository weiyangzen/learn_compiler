# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/core/dc_vm_helper.c

Source group: `group-001387-0a0babbd6141`
Grouped report: `Docs/researches/groups/group-001387-0a0babbd6141_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/core/dc_vm_helper.c`
Purpose: helper routines for GPU/display virtual-memory context tracking and HUBP VMID usage bookkeeping.

Important symbols/configuration:
- `vm_helper_mark_vmid_used()` shifts per-HUBP usage history (`vmid_usage[0] <- [1]`, `[1] <- 1 << pos`).
- `dc_setup_system_context()` calls `dc->hwss.init_sys_ctx()`, caches `dc_phy_addr_space_config` into `dc->vm_pa_config`, sets `valid`, enables `dc->dml2_options.gpuvm_enable`, and invokes `dc_z10_save_init(dc)`.
- `dc_setup_vm_context()` delegates per-VMID setup to `dc->hwss.init_vm_ctx`.
- `dc_get_vmid_use_vector()` ORs both history slots across all `MAX_HUBP`.
- `vm_helper_init()` sets `num_vmid` and zeroes `hubp_vmid_usage`.

Dependencies:
- `vm_helper.h` for `struct vm_helper`.
- `dc.h` for `struct dc`, address-space configs, `MAX_HUBP`, DML2 options, and HWSS hooks.

Integration role:
- Bridges address-space configuration from higher-level DC state into low-level HUBBUB/HUBP programming.
- Maintains lightweight VMID use history likely consumed by scheduling/reuse logic elsewhere.

Risks:
- `vm_helper_mark_vmid_used()` mutates a local copy of `struct vmid_usage` and never writes it back to `vm_helper->hubp_vmid_usage[hubp_idx]`; as shown, the function appears ineffective.
- `1 << pos` assumes `pos` fits the VMID bitmap width.
- `dc_setup_vm_context()` does not null-check `init_vm_ctx`; unlike `init_sys_ctx`, it assumes the hook exists.

Study notes:
- This file is tiny but central to GPUVM enablement flags: `vm_pa_config.valid` and `dml2_options.gpuvm_enable` are side effects worth tracing.
