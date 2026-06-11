# Research: sources/bpf-next/drivers/gpu/drm/amd/ras/ras_mgr/amdgpu_ras_cmd.c

Source group: `group-001608-bce0a60e4778`
Grouped report: `Docs/researches/groups/group-001608-bce0a60e4778_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/ras/ras_mgr/amdgpu_ras_cmd.c`
Purpose: AMDGPU manager-side extensions around the generic RAS command interface, especially error injection and framebuffer address services.

Important symbols/configuration:
- `amdgpu_ras_inject_error()` validates UMC inject addresses, rejects already-retired pages, converts local to XGMI-global addresses when needed, then delegates to `rascore_handle_cmd`.
- `amdgpu_ras_trigger_error_prepare/end()` temporarily disables DF C-state and XGMI PLPD around `XGMI_WAFL` injections.
- `amdgpu_ras_get_ras_safe_fb_addr_ranges()` exports memory partition ranges.
- `ras_translate_fb_address()` and `amdgpu_ras_translate_fb_address()` translate between SOC physical and bank-address forms.
- `amdgpu_ras_submit_cmd()` is the manager entry: VF dispatch, ready checks, reset wait loop, manager-local command handling, fallback to rascore, output-size validation.

Dependencies:
- Uses AMDGPU DPM hooks, XGMI topology, memory partition info, VF path via `amdgpu_virt_ras_handle_cmd()`, and core translation helpers from `ras_cmd.c`.

Integration role:
- Extends generic RAS commands with manager/device-specific policy and validation before invoking rascore or VF transport.

Risks:
- `amdgpu_ras_trigger_error_prepare/end()` ignore most return codes and always return `0`; policy failures are downgraded to warnings.
- `amdgpu_ras_submit_cmd()` waits up to 60 seconds for reset exit via `msleep(1000)` loop, which is simple but coarse.
- Output buffer overrun is caught only after command execution.

Study notes:
- This layer is where injection becomes operationally aware of GPU/XGMI/runtime state.
