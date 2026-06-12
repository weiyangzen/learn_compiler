# Research: sources/gcc/libgcc/config/arc/initfini.c

## Purpose
Implements ARC-specific `.init`/`.fini` handling plus constructor and destructor list walking for libgcc startup objects. It provides the `crtbegin`/`crtend` style glue that runs C++ global constructors and destructors.

## Important APIs/Data Structures
Defines `func_ptr`, static arrays `__CTOR_LIST__`, `__DTOR_LIST__`, `__CTOR_END__`, and `__DTOR_END__`, and static functions `__do_global_dtors` and `__do_global_ctors`. Inline assembly blocks define the actual `_init`/`_fini` section prologues and epilogues used when `CRT_INIT` or `CRT_FINI` is enabled.

## Control Flow
When built as `CRT_INIT`, the file emits section prologues and a destructor runner that walks forward from `__DTOR_LIST__ + 1` until a null terminator. When built as `CRT_FINI`, it emits section epilogues and a constructor runner that walks backward from `__CTOR_END__ - 1` until the `-1` sentinel.

## Dependencies
Uses only plain C plus inline assembly; there are no explicit headers in the file. Its semantics are coupled to linker section ordering and the conventions shared with `crtbegin`/`crtend` style objects.

## Integration Points
This source becomes part of startup/finalization objects rather than the ordinary arithmetic helper set. It integrates with linker-created `.ctors`, `.dtors`, `.init`, and `.fini` sections and with any code that emits global constructors or destructors.

## Risks
Correctness depends heavily on link order and sentinel conventions in constructor/destructor arrays. Because `_init` and `_fini` frames are emitted as raw assembly strings, ABI changes to stack framing or calling convention are easy to miss.

## Test/Build Signals
Build-time selection through `CRT_INIT` and `CRT_FINI` is the main structural signal. Runtime validation requires linking binaries with global constructors/destructors and verifying that initialization and finalization order matches the expected SVR4-style semantics.
