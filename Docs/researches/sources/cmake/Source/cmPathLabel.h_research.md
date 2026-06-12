# Research: sources/cmake/Source/cmPathLabel.h

- Purpose: Declares a lightweight inheritable label type used as a hashed textual enum for path-related classes.
- Important APIs/data structures: `cmPathLabel` stores `Label` and precomputed `Hash`; public APIs are the value constructor, `operator<`, `operator==`, and getters.
- Control flow: Derived types construct the label once, then use comparisons for fast lookup/sorting based on the stored hash instead of lexicographic string order.
- Dependencies: Uses only `std::string`.
- Integration points: Intended as a reusable base for typed labels elsewhere in the CMake source tree.
- Risks: Equality and ordering are hash-based only; collisions are theoretically possible and the header explicitly warns that ordering is not lexical.
- Test/build signals: Useful tests should confirm constructor/getter behavior and document the non-lexicographic semantics expected by consumers.
