## `sources/llvm-project/llvm/include/llvm/Transforms/IPO/Attributor.h`

This chunk is the tail of an LLVM Attributor header and shows part of a switch-based helper that maps LLVM IR attribute kinds to Attributor abstract attribute classes and assumed states.

Important visible symbols:

- `CASE(MustProgress, AAMustProgress, );`
- `CASE(NoUndef, AANoUndef, );`
- `CASE(ReadNone, AAMemoryBehavior, AAMemoryBehavior::NO_ACCESSES);`
- `CASE(ReadOnly, AAMemoryBehavior, AAMemoryBehavior::NO_WRITES);`
- `CASE(WriteOnly, AAMemoryBehavior, AAMemoryBehavior::NO_READS);`
- `llvm_unreachable("hasAssumedIRAttr not available for this attribute kind");`

The code uses a `CASE` macro, undefined immediately after use, to reduce repeated switch cases. The visible mappings associate IR attributes with Attributor analyses:

- `ReadNone` maps to `AAMemoryBehavior::NO_ACCESSES`
- `ReadOnly` maps to `AAMemoryBehavior::NO_WRITES`
- `WriteOnly` maps to `AAMemoryBehavior::NO_READS`
- `MustProgress` and `NoUndef` map to their corresponding AA classes without an extra state argument

Dependencies visible here are LLVM’s assertion/unreachable utility via `llvm_unreachable`, plus Attributor abstract attribute types such as `AAMustProgress`, `AANoUndef`, and `AAMemoryBehavior`.

Integration role: this helper appears to support querying whether an assumed IR attribute is available through the Attributor framework. Unsupported attribute kinds intentionally fall into `llvm_unreachable`, meaning callers are expected to restrict inputs to handled attribute kinds.

Risks and study notes:

- Adding a new IR attribute mapping requires updating this switch/macro block consistently.
- The default path is not recoverable; incorrect caller-side filtering could become a debug-time or optimized-build correctness issue.
- Memory behavior attributes are normalized into `AAMemoryBehavior` states, so `readnone`, `readonly`, and `writeonly` are represented by the same abstract attribute class with different assumed behavior.
- This is the end of the header, closing namespace `AA`, namespace `llvm`, and the include guard `LLVM_TRANSFORMS_IPO_ATTRIBUTOR_H`.
