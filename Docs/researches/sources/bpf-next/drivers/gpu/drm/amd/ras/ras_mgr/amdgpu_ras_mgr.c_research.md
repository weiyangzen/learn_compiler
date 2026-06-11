# Research: sources/bpf-next/drivers/gpu/drm/amd/ras/ras_mgr/amdgpu_ras_mgr.c

Source group: `group-001608-bce0a60e4778`
Grouped report: `Docs/researches/groups/group-001608-bce0a60e4778_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/ras/ras_mgr/amdgpu_ras_mgr.c`
Purpose: top-level AMDGPU unified RAS manager: creation, config, lifecycle, interrupt routing, reset hooks, and command entrypoints.

Important symbols/configuration:
- Config builders initialize ACA, EEPROM, MP1, NBIO, PSP, and UMC sub-configs inside `ras_core_config`.
- `amdgpu_ras_mgr_create_ras_core()` fills IP versions and support flags, then calls `ras_core_create`.
- `amdgpu_ras_mgr_sw_init/hw_init` enable unified RAS only on specific hardware (`MP0 13.0.14` or debug flag), allocate manager state, init rascore, process handling, and VF support.
- Interrupt handlers (`*_handle_fatal_interrupt`, `*_handle_controller_interrupt`, `dispatch_interrupt`) bridge hardware events into rascore/process logic and sequence-number generation.
- `amdgpu_ras_mgr_handle_ras_cmd()` wraps command buffer allocation and submission.
- Other helpers expose RMA status, retired-address checks, NPS mode, EEPROM watermark, reset flow.

Dependencies:
- Heavy dependency on `rascore`, `amdgpu_reset`, `amdgpu_xgmi`, DPM helpers, VF helpers, PSP context, IP-version helpers.

Integration role:
- Main AMDGPU-facing façade around the reusable rascore subsystem.
- Decides when unified RAS exists at all and how it is wired to driver lifecycle.

Risks:
- `amdgpu_ras_mgr_handle_ras_cmd()` copies `input_size` bytes into a fixed page-sized context without visible local bound check.
- Several init helper return values are ignored in `amdgpu_ras_mgr_create_ras_core()`; unsupported MP1/NBIO configs may only surface later.
- Enablement gating is narrow and hardware-version based.

Study notes:
- There are two “ready” concepts: manager-local `ras_is_ready` plus rascore readiness.
- XGMI hive sharing is used for event manager state.
