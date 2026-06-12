# Research: sources/gcc/gcc/tree-if-conv.h

## Purpose

`tree-if-conv.h` is the public interface for GCC's tree-level loop if-conversion implementation. It exposes the entry point used by the pass manager and any internal callers that want to attempt if-conversion on a specific loop.

The header is intentionally minimal: it does not define helper types, policies, or state. Its role is to declare the pass-facing API and keep the implementation details private to `tree-if-conv.cc`.

## Important APIs And Data Structures

### Exported API

- `unsigned int tree_if_conversion (class loop *, vec<gimple *> * = NULL);`

This function accepts:

- `class loop *`
  The loop candidate to analyze and potentially rewrite.
- `vec<gimple *> * = NULL`
  An optional vector used by the implementation to record inserted predicate/runtime-check related GIMPLE references for later reconciliation.

It returns an `unsigned int` todo bitmask in standard GCC pass style, allowing the caller to request follow-up work such as CFG cleanup and SSA updates.

### Data structures

The header does not define any new data structures. It depends on forward visibility of GCC core types such as `loop`, `gimple`, and `vec`, which are expected to be available from surrounding includes in translation units that use this header.

## Control Flow

The header itself contains no executable logic, but it participates in the pass control flow by giving callers access to the single transformation entry point.

Typical call flow, as implied by the implementation, is:

1. A caller identifies a loop worth considering.
2. The caller invokes `tree_if_conversion(loop, preds)`.
3. The callee performs legality analysis, possible loop versioning, optional bitfield lowering, CFG flattening, and returns todo flags.
4. The caller performs required cleanup/update work based on the returned flags.

Within this file, the only control-flow-related mechanism is the include guard:

- `#ifndef GCC_TREE_IF_CONV_H`
- `#define GCC_TREE_IF_CONV_H`
- `#endif`

That prevents duplicate declarations across the GCC build.

## Dependencies

The header has no direct `#include` lines. It relies on inclusion context to supply:

- `class loop`
- `gimple`
- `vec<T>`

This keeps compile-time coupling small, but it also means users must include the relevant GCC core headers before or around this header.

## Integration Points

### With the implementation file

`tree-if-conv.h` binds callers to the implementation in `tree-if-conv.cc` and nothing else. All internal helper routines, temporary state, and transformation mechanics remain private to the `.cc` file.

### With GCC's pass framework

The declared function matches GCC's pass style by returning todo flags rather than performing global cleanup itself. That makes it easy for pass drivers such as `pass_if_conversion::execute` to:

- call the transformation on selected loops,
- aggregate todo bits,
- trigger `cleanup_tree_cfg` and `update_ssa` afterward.

### With optional runtime-predicate bookkeeping

The optional `vec<gimple *> *` parameter is an explicit integration hook for callers that need to track emitted GIMPLE markers across later CFG/loop reconciliation. In the implementation, this is used to validate loop-versioning bookkeeping after transformation.

## Risks

### API fragility

- Because the header relies on externally provided type declarations instead of self-contained includes, include-order mistakes can break builds in new call sites.
- The optional `vec<gimple *> *` parameter has little semantic information at the declaration site. Callers must know the implementation contract from surrounding code or documentation.

### Maintenance risks

- The header is so minimal that interface changes in `tree-if-conv.cc` can easily outpace documentation here. The declaration is accurate but not self-describing.
- If more callers begin using `tree_if_conversion`, the current lack of explanatory comments in the header may become a readability burden.

## Test/Build Signals

### Build signals

- The include guard is the main structural build safeguard.
- The absence of includes makes the header cheap to parse but shifts correctness checking to compile-time availability of `loop`, `gimple`, and `vec`.

### Test signals

- The header has no direct runtime behavior, so regressions manifest indirectly through call sites that compile against it and through tests covering the pass implementation.
- Signature mismatches or missing prerequisite type declarations would surface immediately as compiler errors during GCC builds.
