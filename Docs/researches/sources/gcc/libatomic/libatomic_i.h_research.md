# Research: sources/gcc/libatomic/libatomic_i.h
## Purpose
- Defines the private type system, symbol-generation macros, declarations, and export machinery that every libatomic implementation file relies on.

## Important APIs/Data Structures
- Primitive internal unsigned types `U_1`, `U_2`, `U_4`, `U_8`, `U_16`, plus `U_MAX`, `UWORD`, and `union max_size_u`.
- Symbol and type macros such as `SIZE`, `WSIZE`, `PTR`, `ITYPE`, `UTYPE`, `DECLARE_ALL_SIZED`, `local_`, and `EXPORT_ALIAS`.
- Locking declarations `libat_lock_n` and `libat_unlock_n`, generic entry point declarations, and IFUNC/alias support.

## Control Flow
- Most logic is compile-time: it computes the maximum supported integer width, declares per-size operations, includes `host-config.h`, and then chooses how public symbols are exported.
- If IFUNC is enabled, it emits selector functions that choose alternate implementations at load time; otherwise it uses aliases or direct symbol export.

## Dependencies
- Depends on generated `auto-config.h`, target host configuration, standard integer headers, GCC mode attributes, and configure-time feature macros.

## Integration Points
- This header is the contract for all listed runtime `.c` files.
- It is also where generic routines gain visibility into per-size helpers and where public `__atomic_*` names are connected to internal `libat_*` implementations.

## Risks
- A wrong mode definition, width macro, or alias rule here corrupts the ABI across the whole library.
- IFUNC logic multiplies complexity by introducing build-time and load-time dispatch paths that must stay consistent with actual available implementations.
- The masking and pointer-casting helpers embed assumptions about word size, alignment, and endian handling that other files trust.

## Test/Build Signals
- Its contents are indirectly validated by almost every libatomic test because they all depend on correct symbol generation and size dispatch.
- Build outputs vary materially with `HAVE_INT*`, `HAVE_IFUNC`, `HAVE_ATTRIBUTE_ALIAS`, and related feature macros.
