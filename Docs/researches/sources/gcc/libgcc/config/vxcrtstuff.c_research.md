# Research: sources/gcc/libgcc/config/vxcrtstuff.c

## Purpose
This file is the VxWorks-specific libgcc crtbegin/crtend implementation. Its main job is to register and deregister EH frame information and to bridge differences between VxWorks RTPs, kernel modules, ctor/dtor sections, and init/fini arrays.

## Important APIs/Data Structures
Key exported or generated entry points are the EH registration constructor/destructor pair (`EH_CTOR_NAME`, `EH_DTOR_NAME`), `_init` and `_fini` for shared-library init/fini array execution when `CRTSTUFFS_O` is built, and the section markers `__EH_FRAME_BEGIN__` and `__FRAME_END__`. Important support types include `initfini_ptr` and the linker-provided `__init_array_start/end` and `__fini_array_start/end` symbols.

## Control Flow
The file is almost entirely compile-time configured. It first selects whether init/fini arrays or `.ctors`/`.dtors` sections will be used, then under `CRT_BEGIN` it may define `__dso_handle`, choose constructor/destructor symbol names, emit manual init/fini-array executors for shared libraries, and install EH registration either through constructor attributes or through explicit `.ctors.101` and `.dtors.65434` sections.

Under `CRT_END`, it emits the four-byte zero terminator required at the end of the EH frame section. If neither `CRT_BEGIN` nor `CRT_END` is defined, compilation fails immediately.

## Dependencies
Dependencies include `auto-host.h` for configuration values, GCC target headers, and `unwind-dw2-fde.h` for frame registration APIs. It also depends on VxWorks environment macros such as `__RTP__`, `DEFAULT_USE_CXA_ATEXIT`, `USE_INITFINI_ARRAY`, `CRTSTUFFS_O`, and on linker scripts that define the init/fini array boundary symbols.

## Integration Points
This file is linked as part of crtbegin/crtend handling on VxWorks and therefore integrates directly with the linker, the runtime loader, and libgcc's exception unwinder. It also interfaces with the VxWorks "munch" tool path when constructor sections rather than init/fini arrays are used.

## Risks
The configuration matrix is the main risk: different VxWorks versions and module types want different mechanisms, and an incorrect section or symbol-name choice would silently break EH registration or constructor ordering. The file also carries an explicit FIXME about including `auto-host.h`, which signals a build-architecture compromise.

## Test/Build Signals
The `#error` for missing `CRT_BEGIN`/`CRT_END` is a direct build guard. Useful validation includes building all supported VxWorks variants and confirming constructor ordering plus successful exception unwinding in RTP and shared-library scenarios.
