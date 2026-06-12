# Research: sources/gcc/gcc/config/vms/vms-protos.h

## Purpose
`vms-protos.h` declares the public cross-file interfaces for the OpenVMS GCC target support code. It provides the prototypes needed for C-family pragma handling, builtin patching, and VMS-specific assembly hooks.

## Important APIs/Data Structures
- C/front-end support declarations:
  - `vms_c_register_pragma`
  - `vms_c_common_override_options`
  - `vms_c_get_crtl_ver`
  - `vms_c_get_vms_ver`
- Backend support declaration:
  - `vms_patch_builtins`
- Conditional tree-dependent declarations:
  - `vms_function_section`
  - `vms_start_function`

## Control Flow
- No executable logic exists in this header. The `#ifdef TREE_CODE` block limits section/function hook declarations to translation units that already have the tree-layer types visible.

## Dependencies
- Assumes GCC types such as `section`, `tree`, and `enum node_frequency` are visible in translation units that include the `TREE_CODE`-guarded part.
- Couples the VMS support implementation files `vms-c.cc` and `vms.cc`.

## Integration Points
- Included by `vms.cc` and other target files needing these symbols.
- Supports macro hooks in `vms.h` that reference `vms_c_register_pragma`, `vms_c_get_crtl_ver`, `vms_c_get_vms_ver`, `vms_function_section`, and `vms_start_function`.

## Risks
- Header/interface drift is the primary risk. If function signatures change in implementation files without matching updates here, target builds can fail or, worse, compile with mismatched declarations in permissive modes.
- The conditional `TREE_CODE` declarations require inclusion discipline; including this header too early can hide needed prototypes.

## Test/Build Signals
- Build signal: compilation across the VMS target sources validates prototype consistency.
- Integration signal: successful use of VMS target macros and hooks in `vms.h` confirms this header exposes the required surface.
