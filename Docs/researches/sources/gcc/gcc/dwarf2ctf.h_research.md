# Research: sources/gcc/gcc/dwarf2ctf.h

## Purpose

This header defines the narrow interface between GCC's DWARF emission machinery and the CTF/BTF backend. It declares lifecycle hooks for initialization, per-DIE processing, and finish steps, plus wrapper APIs that let the CTF container layer fetch source-location metadata from GCC DWARF DIEs without depending directly on GCC's internal DWARF data structures.

## Important APIs and Data Structures

- Backend lifecycle and traversal hooks:
  - `ctf_debug_init`
  - `ctf_debug_init_postprocess`
  - `ctf_do_die`
  - `ctf_debug_early_finish`
  - `ctf_debug_finish`
- Source-location wrapper APIs used by the container layer:
  - `ctf_get_die_loc_file`
  - `ctf_get_die_loc_line`
  - `ctf_get_die_loc_col`

The header exposes no concrete CTF structs itself. Its main "data structure" contract is that callers pass `dw_die_ref` handles around rather than inspecting GCC DWARF internals directly.

## Control Flow

The intended flow is straightforward:

1. `ctf_debug_init` sets up backend state before DIE traversal begins.
2. `ctf_do_die` is called during traversal to decide whether a DIE becomes a CTF/BTF record and whether traversal should continue into its children.
3. `ctf_debug_early_finish` emits or hands off collected information once the translation unit is complete.
4. `ctf_debug_finish` handles any remaining late-stage work, especially for BTF output.

Separately, the location wrapper functions are called on demand by the CTF container implementation when consumers need file/line/column metadata associated with already-stored DIE references.

## Dependencies

- Includes `dwarf2out.h` for `dw_die_ref`.
- Includes `flags.h` for debug-format configuration flags used by the implementation.
- The comments explicitly name `ctfc.cc` as a consumer of the location wrapper interface.

## Integration Points

- The file comment describes this as the interface between DWARF and CTF/BTF generation.
- `ctf_do_die` links GCC's DWARF traversal to the CTF backend's type and symbol generation logic.
- The location wrapper APIs are a deliberate boundary: downstream CTF/BTF code consults metadata through this header rather than reaching into GCC's internal DIE representation directly.
- Because both CTF and BTF ride through the same interface, this header is the shared contract for two related debug formats.

## Risks

- The interface is intentionally minimal, so most correctness depends on caller sequencing and on the implementation behind these prototypes.
- `ctf_debug_init_postprocess` is declared here but not implemented in `dwarf2ctf.cc`, which suggests part of the lifecycle is satisfied elsewhere or conditionally; any caller assumptions about where it lives must match the build.
- The wrapper design reduces coupling, but it also means consumers only see what these functions expose. If new metadata is needed, the boundary must be extended explicitly.

## Test and Build Signals

- The include guard `GCC_DWARF2CTF_H` marks this as a stable internal header in the GCC build.
- The comments identify `dwarf2out.cc` and `ctfc.cc` as integration consumers, which is the main build-graph signal visible in this file.
- There are no assertions or tests in the header itself; validation comes from successful integration with the implementation and the surrounding DWARF/CTF/BTF pipeline.
