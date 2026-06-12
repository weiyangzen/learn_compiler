# Research: sources/gcc/gcc/testsuite/objc-obj-c++-shared/objc-test-suite-next-encode-assist-impl.h

## Purpose
This header implements the encoding, size, and alignment helpers that older NeXT runtimes do not expose publicly. The Objective-C execute tests include it to emulate GNU runtime introspection behavior.

## Important APIs/data structures
C helpers or runtime shims: `objc_sizeof_type`, `objc_alignof_type`, `objc_aligned_size`, `objc_promoted_size`, `objc_skip_type_qualifiers`, `objc_skip_typespec`, `objc_skip_offset`, `objc_skip_argspec`, `objc_get_type_qualifiers`, `objc_layout_structure`, and 3 more. Important macros/constants: `_OBJC_TEST_SUITE_NEXT_ENCODE_ASSIST_IMPL_H_`, `MAX`, `MIN`, `ROUND`, `BITS_PER_UNIT`, `STRUCTURE_SIZE_BOUNDARY`.

## Control flow
Executable control flow lives in the helper functions defined here. The main routines are `objc_sizeof_type`, `objc_alignof_type`, `objc_aligned_size`, `objc_promoted_size`, `objc_skip_type_qualifiers`, `objc_skip_typespec`, `objc_skip_offset`, `objc_skip_argspec`, `objc_get_type_qualifiers`, `objc_layout_structure`, and 3 more.

## Dependencies
Local headers: `next-abi.h`. System headers: `<objc/runtime.h>`, `<objc/objc-runtime.h>`.

## Integration points
The file plugs directly into the shared Objective-C testsuite support layer under `objc-obj-c++-shared` and is reused by execute or runtime-compatibility tests rather than by production library code.

## Risks
Key risks are runtime-version branching can drift if platform macros change.

## Test/build signals
As a header, it is validated indirectly by the tests that include it.
