# Research: sources/gcc/gcc/config/aarch64/aarch64-sve-builtins-shapes.h

## Purpose
This header is the exported catalog of SVE/SME builtin shapes. It gives the rest of the AArch64 builtin subsystem stable names for the `function_shape` singletons implemented in `aarch64-sve-builtins-shapes.cc`, letting declarative builtin tables refer to reusable signature and overload patterns without including implementation details.

## Important APIs/Data Structures
- The file consists almost entirely of `extern const function_shape *const ...;` declarations inside `aarch64_sve::shapes`.
- The naming scheme is documented in the header comments. It explains how suffixes such as `_n`, `_opt_n`, `_opt_single`, `_int`, `_uint`, `_wide`, `_lane`, `_pred`, and `_group_selection` alter the generic meaning of shapes like `binary`, `ternary`, `load`, or `store`.
- The exported symbols cover broad categories:
  - generic arithmetic/logical shapes like `binary`, `ternary`, `unary`;
  - memory shapes like `load`, `store`, gather/scatter, and prefetch forms;
  - tuple/permutation/reduction shapes;
  - SME/ZA/ZT-specific shapes such as `binary_za_m`, `read_za`, `write_za`, `ldr_za`, `str_zt`, `inherent_za`, and `write_lane_zt`.

## Control Flow
There is no executable control flow in this header. Its role in control flow is indirect: other files select one of these exported shapes, and the corresponding object in `aarch64-sve-builtins-shapes.cc` then controls builtin construction, overload resolution, and argument checking.

## Dependencies
- It depends on the existence of the `function_shape` type from the surrounding builtin framework.
- It is tightly coupled to `aarch64-sve-builtins-shapes.cc`, which must define every declared symbol.
- Consumers include implementation and definition files that need shape names but not shape internals.

## Integration Points
- SME and SVE2 builtin registration code includes this header to bind intrinsic names to shared shape policies.
- The declaration list is the contract between declarative `.def` files and the shape implementation file.
- The naming-comment block is a maintenance aid: contributors are expected to choose or extend shapes in ways consistent with this taxonomy.

## Risks
- The header is only declarations, so drift between declarations and definitions is a primary risk. A missing definition in the `.cc` file becomes a link-time or registration-time failure.
- The declaration list is large and manually maintained. Adding new shapes in the implementation without exporting them here, or reusing the wrong exported name, can miswire builtin families.
- The naming convention is expressive but overloaded; similar names such as `_opt_n` versus `_opt_single_n` or `_int` versus `_wide` can hide materially different signature behavior.

## Test/Build Signals
- Successful compilation and linkage of AArch64 builtin code is the main signal that these declarations match their definitions.
- Because this file has no logic, effective validation comes from consumers: `.def` tables that reference these symbols and compiler tests that instantiate the corresponding intrinsic families.
- The volume of declarations indicates high fan-out. Any change here has broad build impact across SVE and SME builtin registration.
