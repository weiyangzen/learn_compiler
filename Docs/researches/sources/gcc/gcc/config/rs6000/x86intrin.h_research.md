# Research: sources/gcc/gcc/config/rs6000/x86intrin.h

## Purpose
This header is the high-level x86 intrinsic compatibility entry point for the `rs6000` port. It exists to help port x86 or x86_64 intrinsic-heavy code to powerpc64le by forwarding into the PowerPC-based intrinsic emulation stack.

## Important APIs/Data Structures
- The file intentionally emits a hard error unless `NO_WARN_X86_INTRINSICS` is defined.
- Its only include is `<immintrin.h>`, and that include is itself gated on `__ALTIVEC__`.
- No local typedefs or functions are defined.

## Control Flow
The first control gate is the warning/error opt-in. After that, the include guard applies. If AltiVec support is enabled, the file includes `<immintrin.h>`; otherwise it exposes no additional API surface. This makes the header an explicit policy checkpoint rather than a semantic implementation layer.

## Dependencies
- Direct dependencies are the preprocessor macros `NO_WARN_X86_INTRINSICS` and `__ALTIVEC__`, plus the external `immintrin.h` header.
- The rest of the x86 compatibility surface is inherited from that include tree.

## Integration Points
- This header preserves a familiar x86 include name so existing code can be recompiled with minimal source edits.
- The `__ALTIVEC__` gate ties the compatibility layer to PowerPC vector support rather than generic scalar fallback code.

## Risks
- The header can compile to an empty include on builds without `__ALTIVEC__`, which may produce confusing downstream errors if callers expect all x86 intrinsics to exist.
- The hard error is easy to bypass with `-DNO_WARN_X86_INTRINSICS`, which means questionable semantic portability can enter builds intentionally.

## Test/Build Signals
- Successful use requires an explicit opt-in through `NO_WARN_X86_INTRINSICS`.
- Build validation should include both `__ALTIVEC__` and non-`__ALTIVEC__` cases so missing intrinsic exposure is caught early.
