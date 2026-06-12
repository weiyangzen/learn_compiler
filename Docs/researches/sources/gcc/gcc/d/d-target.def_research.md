# Research: sources/gcc/gcc/d/d-target.def

## Purpose
This file declares the D front end's target hook surface using GCC's hook-definition macros. It is the contract that back ends implement to customize D-specific CPU/OS version identifiers, target-info keys, ModuleInfo section placement, calling convention quirks, and template linkage policy.

## Important APIs/data structures
- `HOOK_VECTOR(TARGETDM_INITIALIZER, gcc_targetdm)`: opens the `gcc_targetdm` hook vector.
- Hook entries:
  - `d_cpu_versions`
  - `d_os_versions`
  - `d_register_cpu_target_info`
  - `d_register_os_target_info`
  - `d_has_stdcall_convention`
- POD fields:
  - `d_minfo_section`
  - `d_minfo_section_start`
  - `d_minfo_section_end`
  - `d_templates_always_comdat`

## Control flow
There is no runtime control flow in this file. It is consumed by GCC hook macros to generate the `gcc_targetdm` structure layout and documentation-bearing hook declarations.

## Dependencies
- `target-hooks-macros.h`: macro framework used to define hook vectors.
- Consumer-side macros such as `DEFHOOK`, `DEFHOOKPOD`, and `HOOK_VECTOR_END`.
- `d-target.h` for the `d_target_info_spec` contract referenced in hook documentation.

## Integration points
- `d-target.cc` calls `targetdm` hooks to populate version identifiers and `getTargetInfo` handlers.
- ModuleInfo emission logic elsewhere depends on the section-name POD hooks.
- Declaration/linkage code depends indirectly on `d_templates_always_comdat` and stdcall policy.

## Risks
- This file is declarative but high impact: changing hook names, signatures, or defaults ripples into every GCC back end that supports D.
- Documentation in the hook definitions also acts as a behavioral contract; silent divergence between docs and implementations would be hard to detect.

## Test/build signals
- Compile-time hook-vector generation is the immediate build signal.
- Runtime/behavioral signals come from target-specific version identifiers, `getTargetInfo`, correct stdcall handling, and ModuleInfo section discovery.
