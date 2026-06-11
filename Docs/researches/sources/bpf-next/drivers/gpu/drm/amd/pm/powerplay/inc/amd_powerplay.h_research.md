# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/inc/amd_powerplay.h

Source group: `group-001591-1b184c170978`
Grouped report: `Docs/researches/groups/group-001591-1b184c170978_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/inc/amd_powerplay.h`
Purpose: umbrella include for common AMD PowerPlay consumer code.

Important symbols/configuration:
- No local declarations beyond includes and guard.
- Pulls in Linux types/errno plus AMDGPU/DM/KGD/CGS shared interfaces.

Dependencies:
- `amd_shared.h`, `cgs_common.h`, `dm_pp_interface.h`, `kgd_pp_interface.h`, `amdgpu.h`.

Integration role:
- Lets PowerPlay sources include one header to access core AMDGPU, display-manager, and kernel types.

Risks:
- Broad include surface increases compile-time coupling.

Study notes:
- This is infrastructure only; substantive PowerPlay contracts live in headers like `hardwaremanager.h`.
