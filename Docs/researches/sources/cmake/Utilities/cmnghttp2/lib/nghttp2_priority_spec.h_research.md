# Research: sources/cmake/Utilities/cmnghttp2/lib/nghttp2_priority_spec.h

## Purpose
This header exposes the internal declaration for priority-spec weight normalization on top of the public `nghttp2_priority_spec` type.

## Important APIs/Data Structures
- Declares `nghttp2_priority_spec_normalize_weight(nghttp2_priority_spec *pri_spec)`.
- The underlying data structure is the public `nghttp2_priority_spec` from `nghttp2/nghttp2.h`.

## Control Flow
- No control flow exists here; it is a narrow declaration header for one helper implemented in `nghttp2_priority_spec.c`.

## Dependencies
- Includes public `nghttp2/nghttp2.h`.
- Uses the standard internal config-header convention.

## Integration Points
- Callers that manipulate priority specs internally can include this header to clamp weights before encoding or comparing them.
- The implementation also defines additional helpers not declared here, so some users may get those declarations from public headers instead of this internal one.

## Risks
- The narrow surface can obscure the fact that related helpers exist in the `.c` file; declaration ownership depends on the public header arrangement staying consistent.
- Any mismatch with public weight constants would create confusing behavior at the API boundary.

## Test/Build Signals
- Compilation ensures the helper remains declared with the right public type.
- Runtime validation is simple boundary testing around min/max weights.
