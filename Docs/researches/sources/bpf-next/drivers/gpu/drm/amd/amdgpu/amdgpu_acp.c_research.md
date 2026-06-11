# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_acp.c

Source group: `group-001318-b3a22dfc9c36`
Grouped report: `Docs/researches/groups/group-001318-b3a22dfc9c36_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_acp.c`
Purpose: AMD Audio Co-Processor IP block integration inside AMDGPU, including init/fini, power-domain control, MFD child creation, and low-level ACP reset/clock sequencing.

Important symbols/configuration:
- IP block entrypoints: `acp_sw_init/fini`, `acp_hw_init/fini`, `acp_suspend/resume`, `acp_set_powergating_state`
- Power-domain wrapper: local `struct acp_pm_domain`, `acp_poweroff`, `acp_poweron`
- Quirk table `acp_quirk_table` sets `acp_machine_id = ST_JADEITE` for specific DMI systems.
- MFD/resource layout differs by platform:
  - `ST_JADEITE`: 2 child cells, 3 resources
  - default: 4 child cells, 5 resources
- Exported IP block descriptor: `const struct amdgpu_ip_block_version acp_ip_block`

Dependencies/integration:
- Uses CGS accessors and `amd_acp_hw_init` via `acp_gfx_if.h`.
- Talks to SMU power gating via `amdgpu_dpm_set_powergating_by_smu`.
- Creates Linux MFD child devices like `acp_audio_dma` and `designware-i2s`, with `struct resource` and `struct i2s_platform_data`.
- Stores runtime state in `adev->acp` from `amdgpu_acp.h`.

Risks:
- Resource allocation and cleanup are hand-rolled across several branches; failure paths must keep `i2s_pdata`, `acp_res`, `acp_cell`, and `acp_genpd` consistent.
- `i2s_pdata` is freed only on failure; after successful `mfd_add_devices`, ownership depends on MFD/platform-device semantics and is not documented here.
- `acp_hw_fini` waits for status after disabling the clock but checks `if (val & 0x1) break;`, which looks asymmetrical with init and may warrant review.
- ACP absence is signaled by `amd_acp_hw_init` returning `-ENODEV`; the driver then power-gates ACP and treats it as non-fatal.

Study notes:
- This is a hybrid GPU/audio integration file: AMDGPU is acting as the parent for ACP child devices.
- Good file to study Linux MFD + generic PM domain integration inside a DRM driver.
