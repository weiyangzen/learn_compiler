# Research: sources/gcc/gcc/config/aarch64/aarch64-sve-builtins-sme.h

## Purpose
This header publishes the SME builtin implementation entry points as `function_base` singletons under `aarch64_sve::functions`. It is the declaration-side counterpart to the `FUNCTION(...)` registrations in `aarch64-sve-builtins-sme.cc`.

## Important APIs/Data Structures
- The file exports `extern const function_base *const ...;` symbols for each SME builtin implementation family, including:
  - state and count helpers such as `arm_has_sme`, `arm_in_streaming_mode`, and `svcnts*`;
  - ZA load/store/read/write/zero/undef forms;
  - ZT0 load/store/write/LUT forms;
  - arithmetic and dot-product families like `svadd_za`, `svmla_za`, `svdot_za`, `svsudot_za`, `svusmopa_za`, and `svvdot_lane_za`.
- These symbols are not one-per-overload. They represent implementation objects reused across many concrete builtin instances generated elsewhere by shape/type/group expansion.

## Control Flow
The header itself has no runtime behavior. Its control-flow role is to let other compilation units refer to named SME implementation singletons without including the `.cc` file. During builtin registration, these pointers are paired with shapes and declaration-table entries to form complete intrinsic definitions.

## Dependencies
- It depends on the `function_base` abstraction from the surrounding AArch64 SVE builtin framework.
- It is directly coupled to `aarch64-sve-builtins-sme.cc`, which must define every exported symbol.
- It is used alongside shape declarations and the SME definition table.

## Integration Points
- Consumers can include this header when they need SME implementation symbols but not implementation internals.
- `aarch64-sve-builtins-sme.cc` is the defining translation unit; `aarch64-sve-builtins-sme.def` provides the declarative inventory that ultimately references many of these exported function objects through the registration machinery.
- The broader SVE/SME builtin builder combines these implementation pointers with shape metadata to create the full intrinsic surface.

## Risks
- The main risk is declaration/definition drift. If a `FUNCTION(...)` symbol is added or renamed in the `.cc` file without updating this header, integration breaks.
- The symbol list is long and manually curated, which raises maintenance cost when new SME revisions add more families.
- Some names represent closely related behaviors, such as `svread_za` versus `svreadz_za` or `svwrite_zt` versus `svwrite_lane_zt`; misuse in consumers could bind the wrong implementation while still type-checking.

## Test/Build Signals
- Link success is the immediate build signal that declarations and definitions match.
- Because there is no local logic, meaningful validation comes from end-to-end intrinsic registration and code-generation tests that instantiate the exported implementations through the builder framework.
- The header’s breadth mirrors SME feature growth, so regressions here often show up as missing symbol or unresolved-reference failures in AArch64 builtin builds.
