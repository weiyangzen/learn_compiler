# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dc.h

Source group: `group-001387-0a0babbd6141`
Grouped report: `Docs/researches/groups/group-001387-0a0babbd6141_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dc.h`
Purpose: the main public Display Core interface and type hub. It defines capabilities, runtime state objects, update descriptors, link/sink interfaces, power/debug knobs, and most external entry points used by the rest of AMD DC.

Important symbols/configuration:
- Global limits/versioning: `DC_VER`, `MAX_SURFACES`, `MAX_PLANES`, `MAX_STREAMS`, `NUM_FAST_FLIPS_TO_STEADY_STATE`.
- Core capability/state structs:
  - `struct dc_caps`: ASIC/display feature limits, plane/color capabilities, DMUB/clock/SubVP settings.
  - `struct dc_config`: driver-supplied policy/config flags at DC creation.
  - `struct dc_debug_options`: extensive runtime/debug/wa overrides controlling clocks, power states, DML/FAMS/SubVP/DP behavior.
  - `struct dc`: top-level object holding caps/config/debug, `current_state`, `res_pool`, `hwss`, clocks, links, VM config, scratch state, DML/DML2 options.
- Plane/color pipeline:
  - `struct dc_plane_state`: full plane programming state, including addressing, geometry, tiling/DCC, color transforms, MCM/3DLUT/shaper state, update flags, status, and `kref`.
  - `struct dc_transfer_func`, `struct dc_3dlut`, `struct dc_plane_cm`, `struct dc_plane_status`.
  - `union surface_update_flags` classifies plane mutations into fast/medium/full categories.
- VM and QoS:
  - `struct dc_phy_addr_space_config`, `struct dc_virtual_addr_space_config`, `struct dc_qos_info`.
- Link/sink abstractions:
  - `struct dc_link` is very large: connection topology, training state, DPCD caps, PSR/Replay state, bandwidth allocation, HPD/AUX/DDC integration, encoder mapping.
  - `struct dc_sink` carries EDID-derived state plus link backpointer and `kref`.
- Debug/ABI-like capture:
  - `struct dc_register_software_state` records the software values that drive hardware register programming across HUBP/HUBBUB/DPP/DCCG/DSC/MPC/OPP/OPTC. This is effectively a debug schema.

Dependencies:
- Pulls in nearly every public DC subsystem header: `dc_types.h`, `dc_state.h`, `dc_plane.h`, link/gpio/logger/hdcp types, hardware block headers, DML/DML2, DMUB command definitions, SPL types.
- Many APIs depend on opaque/private structs declared here (`pipe_ctx`, `resource_pool`, `link_service`, etc.) but implemented elsewhere.

Integration role:
- This header is the contract between DC core, DM, hardware sequencing, link management, color management, VM setup, DMUB services, and debugging/benchmark tooling.
- `dc_surface.c`, `dc_vm_helper.c`, and `dc_dmub_srv.c` all rely directly on object layouts and flags defined here.

Risks:
- The interface is extremely wide; many structs mix policy, cached state, and hardware-facing fields, making ABI/layout changes risky even inside-kernel.
- Several embedded value objects also contain `kref`s (`dc_transfer_func`, `dc_3dlut`, `dc_plane_cm`), so raw copies of enclosing structs can be subtle.
- Huge debug/config surfaces (`dc_debug_options`, `dc_config`) increase combinatorial behavior and make feature interactions hard to reason about.
- `dc_register_software_state` is effectively a mirrored register-programming model; drift between comments/schema and actual programming code is a maintenance hazard.

Study notes:
- For this subset, the most relevant anchors are `struct dc`, `struct dc_plane_state`, VM config structs, and the DMUB-facing flags in `dc_caps`/`dc_debug_options`.
- The plane update taxonomy (`UPDATE_TYPE_FAST/MED/FULL` + `surface_update_flags`) explains why some DMUB fast-flip paths exist.
