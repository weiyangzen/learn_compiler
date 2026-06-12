# Research: sources/gcc/libgcc/crtstuff.c

## Purpose
`crtstuff.c` builds the startup and shutdown objects that libgcc links around user code. Depending on whether it is compiled as `CRT_BEGIN` or `CRT_END`, it emits constructor/destructor sentinel tables, init/fini hooks, EH frame registration, and transactional-memory clone registration so C++ static initialization and unwinding work without extra linker helpers.

## Important APIs/data structures
- `func_ptr` is the core function-pointer type used for ctor/dtor tables.
- `__CTOR_LIST__`, `__DTOR_LIST__`, `__CTOR_END__`, and `__DTOR_END__` delimit legacy constructor/destructor arrays when `.init_array`/`.fini_array` are not used.
- `__EH_FRAME_BEGIN__` and `__FRAME_END__` mark unwind metadata for `__register_frame_info*` and `__deregister_frame_info*`.
- `__TMC_LIST__` and `__TMC_END__` delimit transactional-memory clone tables consumed by `_ITM_registerTMCloneTable` and `_ITM_deregisterTMCloneTable`.
- `__dso_handle` and weak `__cxa_finalize` support per-DSO destructor finalization.

## Control flow
- Compile-time configuration dominates runtime behavior. Preprocessor branches choose ELF vs non-ELF flows, `.init`/`.fini` vs `.init_array`/`.fini_array`, and whether EH/TM registries are emitted.
- In `CRT_BEGIN` builds, the file emits begin sentinels plus helper routines such as `frame_dummy`, `register_tm_clones`, and `__do_global_dtors_aux`.
- Destructor flow is guarded by a static `completed` flag, optionally calls `__cxa_finalize`, then walks the dtor list or relies on `.fini_array`, then deregisters TM clones and EH frames.
- In `CRT_END` builds, the file emits end sentinels and the constructor-dispatch routine that walks backward from `__CTOR_END__` until the `-1` marker.

## Dependencies
- Includes GCC target configuration headers plus `unwind-dw2-fde.h`.
- Depends on target macros such as `OBJECT_FORMAT_ELF`, `HAVE_LD_EH_FRAME_HDR`, `DEFAULT_USE_CXA_ATEXIT`, section-assembly macros, and visibility support.
- Optionally depends on libc/loader services like `atexit`, `__cxa_finalize`, and `dl_iterate_phdr`-related configurations.

## Integration points
- Linked into `crtbegin*.o` and `crtend*.o`, not used as a standalone runtime source.
- Cooperates with linker section ordering and target linker scripts; many symbols only make sense if the toolchain places section fragments in the expected order.
- Exposes weak references to libgcc unwinder entry points and transactional-memory runtime hooks.

## Risks
- Behavior is highly target- and linker-dependent; wrong section macros or visibility rules can silently break static initialization or unwinding.
- Legacy `.ctors`/`.dtors` scanning relies on sentinel layout, so malformed sections can call unintended pointers.
- Recursive finalization is explicitly considered, but any mismatch between registration and deregistration paths can leak or corrupt unwind state.

## Test/build signals
- The file is intentionally multi-built with different defines such as `CRT_BEGIN`, `CRT_END`, `CRTSTUFFS_O`, and target section macros.
- Build success depends on assembler/linker support for the selected init/fini mechanism.
- There are no self-tests here; evidence of correctness is successful toolchain linkage, constructor execution, destructor execution, and working EH/TM registration on target binaries.
