# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/mpc/dcn32/dcn32_mpc.h

Source group: `group-001437-859b10dbc8bf`
Grouped report: `Docs/researches/groups/group-001437-859b10dbc8bf_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/mpc/dcn32/dcn32_mpc.h`
- Purpose: DCN3.2 header that extends the DCN3 register schema with `MPCC_MCM_*` movable color-management registers and declares the DCN3.2-specific programming entry points.
- Important symbols/configuration:
  - `MPC_REG_LIST_DCN3_2` appends movable CM location control, MPCC-local shaper, MPCC-local 3DLUT, MPCC-local 1DLUT, and MCM memory power control registers to the DCN3 list.
  - `MPC_COMMON_MASK_SH_LIST_DCN32` adds field definitions for MCM location, shaper, 3DLUT, 1DLUT, and MCM memory power states.
  - `struct dcn32_mpc_registers` is layout-compatible with the DCN3 shared register-variable lists.
  - Prototypes expose the lower-level helpers, not just top-level programming functions, which is why DCN4.01 can directly reuse them.
- Dependencies: includes both `dcn20/dcn20_mpc.h` and `dcn30/dcn30_mpc.h`; relies on DCN3 shared types such as `struct dcn30_mpc_registers`, `struct dcn30_mpc_shift`, and `struct dcn30_mpc_mask`.
- Integration role: this header is the schema contract for the new MPCC-local CM pipeline; later generations import it to reuse both register layout and helper implementations.
- Risks:
  - The API surface is broad; many helper functions are externally visible and can be misused out of sequencing.
  - The register list is very large and repetitive, raising maintenance cost when silicon changes.
  - `struct dcn32_mpc_registers` duplicates the same component lists rather than defining a distinct wrapper type hierarchy.
- Study notes:
  - The visible split is: OGAM/output CSC remain DCN3-style, while shaper/3DLUT/1DLUT move under `MPCC_MCM_*`.
  - This header explains the reuse pattern in `dcn401_mpc.c`, which calls many `mpc32_*` helpers directly.
