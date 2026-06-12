# Research: sources/bison/src/Sbitset.h

- Purpose: Declares a minimal byte-packed bitset abstraction used where Bison wants lower overhead than the generic bitset library.
- Important APIs/data structures: `typedef unsigned char *Sbitset`, `Sbitset__Index`, byte/bit macros such as `Sbitset__nbytes`, `Sbitset__bit_mask`, `Sbitset__last_byte_mask`, mutation/query macros `Sbitset__test`, `Sbitset__set`, `Sbitset__reset`, `Sbitset__zero`, `Sbitset__ones`, `Sbitset__or`, and iterator macro `SBITSET__FOR_EACH`.
- Control flow: Callers allocate a buffer, mutate bits through macros, and iterate set bits through a nested-loop macro that scans nonzero bytes and then individual bit positions.
- Dependencies: Standard integer and character-width facilities plus whatever includes provide `FILE`, `bool`, `memset`, and `struct obstack` in translation units that include it.
- Integration points: Used heavily by `AnnotationList` to represent per-kernel-item contributor sets without the heavier generic `bitset` API.
- Risks: The API forbids `nbits == 0`; `SBITSET__FOR_EACH` expands to two loops so `break` and `continue` have non-obvious behavior; whole-byte operations may touch padding bits beyond the logical bit count.
- Test/build signals: The comments document the nonzero-bit-count precondition and the iterator caveat, which are the key usage signals for maintainers.
