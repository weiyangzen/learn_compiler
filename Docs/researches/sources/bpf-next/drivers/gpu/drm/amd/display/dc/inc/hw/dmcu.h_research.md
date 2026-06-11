# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/inc/hw/dmcu.h

Source group: `group-001431-3c223e11ae97`
Grouped report: `Docs/researches/groups/group-001431-3c223e11ae97_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/inc/hw/dmcu.h`
- Abstraction for the display microcontroller unit used for PSR, firmware load/init, and a few sideband protocols.
- Key pieces are `enum dmcu_state`, `struct dmcu_version`, `struct dmcu`, and `dmcu_funcs` covering firmware load/init, PSR setup/state/wait-loop control, PHY lock/unlock, EDID/VSDB messaging, and optional secure-display CRC forwarding.
- Integration/risk notes: linked from `resource_pool.dmcu` and interacts with links and PSR contexts. Risks are firmware-state assumptions (`UNLOADED`/`LOADED_UNINITIALIZED`/`RUNNING`), side effects from cached wait-loop values, and compile-time feature splits under `CONFIG_DRM_AMD_SECURE_DISPLAY`.
