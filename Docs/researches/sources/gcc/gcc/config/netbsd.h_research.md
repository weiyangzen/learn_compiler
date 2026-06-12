# Research: sources/gcc/gcc/config/netbsd.h

## Purpose
This is the base NetBSD target configuration header. It centralizes common CPP builtins, library specs, native-in-tree path overrides, shared-library init/fini emission, libc capability policy, wide-character types, and builtin patch initialization.

## Important APIs/data structures
- `NETBSD_OS_CPP_BUILTINS_COMMON()` and `NETBSD_CPP_SPEC`: define OS preprocessor symbols and flags for `-posix` and `-pthread`.
- `NETBSD_NATIVE` section: overrides include search paths and standard executable/startfile prefixes for compilers integrated into the NetBSD source tree.
- `NETBSD_LIB_SPEC` and `NETBSD_LIBGCC_SPEC`: choose libraries based on `-pthread`, `-posix`, profiling, `-shared`, and `-symbolic`.
- `LINK_EH_SPEC`: enables `--eh-frame-hdr` when supported.
- `COLLECT_SHARED_INIT_FUNC` and `COLLECT_SHARED_FINI_FUNC`: emit `.init` and `.fini` wrappers.
- Type and capability settings: `TARGET_LIBC_HAS_FUNCTION`, `TARGET_POSIX_IO`, `WCHAR_TYPE`, `WCHAR_TYPE_SIZE`, `WINT_TYPE`.
- `SUBTARGET_INIT_BUILTINS`: calls `netbsd_patch_builtins()`.

## Control flow
Most behavior is declarative macro configuration. The main dynamic element is macro-expanded execution of `netbsd_patch_builtins()` during builtin initialization, plus collector-side printing of `.init` and `.fini` wrapper code.

## Dependencies
- Depends on GCC target configuration infrastructure and the NetBSD helper declaration in `netbsd-protos.h`.
- Uses libc feature policy helper `no_c99_libc_has_function`.
- The native mode branches depend on NetBSD filesystem layout conventions.

## Integration points
- Acts as the common base included by NetBSD subtargets, including the ELF-specialized layer.
- Influences preprocessing, driver library selection, collector-generated startup code, and builtin symbol mapping.

## Risks
- Driver spec strings duplicate policy and are easy to desynchronize from actual NetBSD library naming.
- Native-path overrides assume stable system layout under `/usr/include`, `/usr/libexec`, and `/usr/lib`.
- The target explicitly disables “has C99 libc function” queries, so future libc improvements must be considered intentionally.

## Test/build signals
- Should be exercised by preprocessing tests, link-driver tests, shared-library constructor/destructor tests, and builtin symbol tests.
- Presence of `NETBSD_NATIVE` branches signals the need for both in-tree and standalone configuration coverage.

