# Research: sources/gcc/config/gxx-include-dir.m4

## Purpose
`gxx-include-dir.m4` computes the install location for GCC’s C++ headers, respecting runtime-library layout choices and explicit user overrides.

## Important APIs/Data Structures
The single macro `TL_AC_GXX_INCLUDE_DIR` sets `gxx_include_dir` and `libstdcxx_incdir` via shell case analysis over `with_gxx_include_dir`, `enable_version_specific_runtime_libs`, `gcc_version`, `with_cross_host`, `prefix`, and `target_alias`.

## Control Flow
If `--with-gxx-include-dir` is malformed as bare `yes`, configure errors. If it is unset, the macro chooses either a version-specific runtime path under `$(libsubdir)/include/c++` or a prefix-based `include/c++/$(gcc_version)` path, with an extra `${target_alias}` prefix for cross-host installs. Any explicit directory overrides the computed default.

## Dependencies
The macro depends on surrounding configure logic to have already defined variables such as `gcc_version`, `libsubdir`, and cross-host indicators. It does not perform filesystem probes.

## Integration Points
Its substitutions coordinate install paths across GCC and libstdc++ so generated headers and make rules agree on where public C++ headers should land.

## Risks
Because the logic is purely convention-based, any mismatch with GCC or libstdc++ directory policy will produce coherent but wrong install paths. Cross cases are especially sensitive because `${prefix}/${target_alias}` is baked directly into the default.

## Test/Build Signals
There is no active probe output beyond configure substitutions, so downstream install layout is the main signal. Incorrect results typically surface during `make install` or when consumers cannot locate libstdc++ headers.
