# Research: sources/gcc/gcc/config/aarch64/aarch64-sve-builtins-sve2.h

## Purpose
This header declares the `function_base` objects that represent SVE2-related builtin families inside GCC's `aarch64_sve::functions` namespace. It is the symbol bridge between declarative builtin lists and the implementation code that builds, resolves, folds, and expands those intrinsics.

## Important APIs/Data Structures
- Namespace `aarch64_sve::functions` contains `extern const function_base *const NAME;` declarations for each builtin family.
- The declarations are typed as `function_base` pointers, meaning each symbol names a behavior object rather than a simple enum. The shared SVE framework queries these objects for call properties, type handling, and expansion behavior.
- The header includes SVE2 names declared in the `.def` inventory, but also related bridge and newer-extension names such as `svcntp`, `svcvt1`, `svmlallbb`, `svqcvtn`, `svunpk`, `svzipq`, `svluti2_lane`, and `svluti4_lane`. That indicates this header is a consolidated declaration surface for symbols used by the SVE builtin implementation, not a one-to-one mirror of the specific `-sve2.def` file.

## Control Flow
This file has no executable logic. Its control role is compile-time linkage:
1. The implementation in [aarch64-sve-builtins.cc](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/config/aarch64/aarch64-sve-builtins.cc) includes this header.
2. The master builtin inventory expands entries into `function_group_info` records that store `&functions::NAME`.
3. During `handle_arm_sve_h`, `function_builder::register_function_group` walks those groups and uses the referenced `function_base` objects to build decls and later to drive resolution and expansion.
4. When a builtin is called, `function_instance::call_properties`, `gimple_folder`, and `function_expander` dispatch back through the `function_base` pointer declared here.

## Dependencies
- Depends on prior declarations of `function_base`, supplied by the core SVE builtin headers included before it in the `.cc` file.
- Consumed directly by [aarch64-sve-builtins.cc](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/config/aarch64/aarch64-sve-builtins.cc).
- Must remain consistent with the actual definitions of the `functions::NAME` objects, which are expected to live in other SVE builtin support translation units/headers.
- Must track names emitted from `.def` files, especially [aarch64-sve-builtins-sve2.def](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/config/aarch64/aarch64-sve-builtins-sve2.def), because the generated group tables take addresses of these symbols.

## Integration Points
- Used as the declaration source for the `function_groups[]` SVE registration table in the `.cc` file.
- Ties declarative macro inventories to concrete behavior objects without requiring the `.def` files to include implementation headers directly.
- Acts as a compile-time contract across multiple builtin domains: classic SVE, SVE2, SVE2.1, and some Neon-SVE bridge style operations share the same `functions` namespace surface.

## Risks
- This file can drift from the inventories. If a builtin is added to a `.def` list but omitted here, the generated `&functions::NAME` reference will fail to compile.
- It also can drift from actual definitions. A declaration with no matching definition creates a linker failure that is disconnected from the originating `.def` entry.
- Because the header is a flat symbol list, it does not encode extension requirements or typing rules; reviewers must consult the `.def` inventory and shape framework to validate semantic correctness.
- The presence of declarations beyond strict SVE2 content makes maintenance slightly harder: changes intended for one extension family can look unrelated in this aggregated symbol list.

## Test/Build Signals
- The main signal is compile/link integrity. Missing declarations break compilation in `aarch64-sve-builtins.cc`; missing definitions break final linkage.
- Functional coverage is indirect: once these symbols are wired into `function_groups[]`, frontend parsing, overload resolution, and expansion paths exercise the referenced `function_base` objects.
- Any mismatch between header declarations and `.def` inventories is usually caught quickly by the table construction code that takes addresses of `functions::NAME`.
