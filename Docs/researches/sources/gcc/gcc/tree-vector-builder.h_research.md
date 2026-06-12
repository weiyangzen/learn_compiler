# Research: sources/gcc/gcc/tree-vector-builder.h

## Purpose
This header defines `tree_vector_builder`, GCC's tree-specific specialization of the generic `vector_builder` framework. Its role is to turn a stream of scalar `tree` constants into a compact internal encoding suitable for `VECTOR_CST` nodes, while providing policy decisions about equality, step detection, overflow preservation, and vector-shape metadata.

## Important APIs/Data Structures
- `class tree_vector_builder : public vector_builder<tree, tree, tree_vector_builder>`: derives from the generic builder using CRTP so the base template can call back into tree-specific hooks.
- Constructors and mutators:
  - `tree_vector_builder()`
  - `tree_vector_builder(tree type, unsigned int npatterns, unsigned int nelts_per_pattern)`
  - `void new_vector(tree type, unsigned int npatterns, unsigned int nelts_per_pattern)`
  - `tree build()`
  - `tree type() const`
- Policy hooks consumed by the base template:
  - `equal_p(const_tree, const_tree)`: element equality via `operand_equal_p(..., OEP_BITWISE)`.
  - `allow_steps_p()`: permits stepped encodings only for integral vector element types.
  - `integral_p(const_tree)`: accepts `INTEGER_CST` elements as step-capable.
  - `step(const_tree, const_tree)`: computes delta between adjacent constants using `wide_int`.
  - `apply_step(tree, unsigned int, const wide_int &)`: implemented in the `.cc` file.
  - `can_elide_p(const_tree)`: allows elision unless doing so would drop meaningful overflow state from a constant.
  - `note_representative(tree *, tree)`: preserves overflow-marked representatives when duplicate/elided elements are merged.
- Shape/introspection helpers required by the base template:
  - `shape_nelts`, `nelts_of`, `npatterns_of`, `nelts_per_pattern_of`.
- Stored state:
  - `tree m_type`: final vector type being built.

## Control Flow
Construction starts with either the explicit constructor or `new_vector`, both of which store the target vector type in `m_type` and initialize the base `vector_builder` with `TYPE_VECTOR_SUBPARTS(type)`, the requested pattern count, and elements per pattern.

Once initialized, the inherited `vector_builder` manages element accumulation and compression. During that process it calls back into this class to answer type-specific questions:
- whether two `tree` elements are bitwise equal,
- whether stepped encoding is legal,
- how to interpret and subtract integer constants,
- whether a candidate element can be elided,
- and how to preserve overflow information when multiple equal representatives compete.

The final emission step is `build()`, defined in the `.cc` file, which consumes the finalized generic encoding and constructs the `VECTOR_CST`.

## Dependencies
- Direct include: `vector-builder.h`, which provides the generic compression and encoding framework.
- GCC tree APIs and macros assumed by inline methods: `TYPE_VECTOR_SUBPARTS`, `VECTOR_CST_NELTS`, `VECTOR_CST_NPATTERNS`, `VECTOR_CST_NELTS_PER_PATTERN`, `operand_equal_p`, `INTEGRAL_TYPE_P`, `TREE_TYPE`, `TREE_CODE`, `INTEGER_CST`, `TREE_OVERFLOW`, `TREE_OVERFLOW_P`, and `wide_int` arithmetic.

## Integration Points
- This header is the tree-specialization layer between generic vector-constant encoding and GCC's `tree` representation.
- Consumers elsewhere in GCC can instantiate `tree_vector_builder` whenever they need to build encoded vector constants without manually managing `VECTOR_CST` layout.
- The class depends on the base `vector_builder` respecting CRTP conventions; all of the static and instance helpers here exist to satisfy that integration contract.

## Risks
- Equality is bitwise (`OEP_BITWISE`), which is precise for constant encoding but could reject semantically equivalent trees with different bit-level forms if callers expected canonicalized equality.
- `allow_steps_p()` intentionally excludes non-integral types to avoid rounding issues; code that expects floating-point linear sequences to compress will not get that encoding.
- Overflow handling is delicate. `can_elide_p()` and `note_representative()` explicitly try not to lose `TREE_OVERFLOW` information, so future changes to GCC's overflow conventions would need synchronized updates here.
- The header assumes vector shape queries like `TYPE_VECTOR_SUBPARTS` and `VECTOR_CST_NELTS_PER_PATTERN` remain valid and compatible with the generic builder's notion of shape.

## Test/Build Signals
- The inline-heavy design means many failures will surface as compile-time integration errors with `vector-builder.h` or as checking-build assertions when representative overflow handling is inconsistent.
- The strongest behavioral signals come indirectly from GCC vector constant creation, folding, and vectorizer tests that exercise `VECTOR_CST` encoding paths.
- Because the header defines several template callbacks inline, ABI issues are minimal, but semantic regressions could appear broadly wherever vector constants are constructed.
