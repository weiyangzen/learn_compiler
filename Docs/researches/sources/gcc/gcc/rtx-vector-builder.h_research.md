# Research: sources/gcc/gcc/rtx-vector-builder.h

## Purpose
`rtx-vector-builder.h` defines the RTL specialization of GCC's generic `vector_builder` template. It describes how vector constants of type `rtx` are compared, compressed, stepped, and materialized.

## Important APIs/Data Structures
- `class rtx_vector_builder : public vector_builder<rtx, machine_mode, rtx_vector_builder>` is the main specialization.
- Public API:
  - default constructor and `rtx_vector_builder(machine_mode, unsigned int, unsigned int)`
  - `rtx build(rtvec)`
  - `rtx build()`
  - `machine_mode mode() const`
  - `void new_vector(machine_mode, unsigned int, unsigned int)`
- Private specialization hooks required by `vector_builder`:
  - `equal_p`, `allow_steps_p`, `integral_p`, `step`, `apply_step`
  - `can_elide_p`, `note_representative`
  - static shape helpers `shape_nelts`, `nelts_of`, `npatterns_of`, and `nelts_per_pattern_of`
  - cache helper `find_cached_value`
- State is just `machine_mode m_mode`, with element storage owned by the base template.

## Control Flow
- `new_vector` seeds `m_mode` and forwards the element-count shape from `GET_MODE_NUNITS(mode)` into the base class.
- `equal_p` uses `rtx_equal_p`, so element identity is structural RTL equality rather than pointer equality.
- `allow_steps_p` only permits stepped compression when the inner mode is an integer mode, avoiding floating-point rounding ambiguities.
- `integral_p` and `step` define the arithmetic protocol for stepped series using `CONST_SCALAR_INT_P` and `wi::to_poly_wide`.
- `can_elide_p` always returns true and `note_representative` is a no-op, signaling that this specialization does not need extra bookkeeping while compressing repeated values.

## Dependencies
- Includes `vector-builder.h`, with the expectation that RTL types and helpers are already available to includers.
- Uses RTL queries/macros such as `GET_MODE_NUNITS`, `GET_MODE_INNER`, `CONST_VECTOR_NUNITS`, `CONST_VECTOR_NPATTERNS`, `CONST_VECTOR_NELTS_PER_PATTERN`, `CONST_SCALAR_INT_P`, and `rtx_equal_p`.
- The non-inline materialization logic lives in `rtx-vector-builder.cc`.

## Integration Points
- Backend code generating `CONST_VECTOR` RTL can use this specialization directly while reusing the generic compression logic from `vector_builder`.
- The static `*_of` methods make existing `CONST_VECTOR` nodes readable by the base class, allowing round-tripping between built nodes and builder metadata.

## Risks
- The header assumes callers include it in a context where RTL machinery is visible; it does not include `rtl.h` directly.
- `allow_steps_p` intentionally excludes non-integer inners, so clients wanting floating-point series must use a different construction path.
- The friend/template coupling means base-class protocol changes can break this specialization in non-obvious ways.

## Test/Build Signals
- Most behavior is inline/template-based, so compiler errors are the first line of validation.
- Runtime test coverage would come from vector constant folding and RTL generation suites that exercise repeated, stepped, and canonical vector values.
