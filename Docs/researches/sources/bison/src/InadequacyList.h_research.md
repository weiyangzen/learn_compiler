# Research: sources/bison/src/InadequacyList.h

- Purpose: Declares the linked-list node type used to describe IELR inadequacies, currently specialized to conflict inadequacies.
- Important APIs/data structures: `InadequacyListNodeCount`, signed `ContributionIndex`, sentinel constants `ContributionIndex__none` and `ContributionIndex__error_action`, `Conflict`, and `struct InadequacyList`; public APIs `InadequacyList__new_conflict`, `InadequacyList__delete`, `InadequacyList__getShiftContributionIndex`, `InadequacyList__getContributionToken`, and `InadequacyList__prependTo`.
- Control flow: The interface models a simple lifecycle of constructing a conflict node, querying contribution metadata, chaining it into a per-state list, and later freeing the list.
- Dependencies: `<bitset.h>`, `gram.h`, `state.h`, and `symtab.h`.
- Integration points: `AnnotationList` stores pointers to these nodes and relies on the contribution ordering and special shift/error sentinel semantics defined here.
- Risks: Ownership of the `actions` bitset transfers into the node, and `ContributionIndex` must remain signed because negative sentinel values are part of the public contract.
- Test/build signals: The large block of documented preconditions and postconditions serves as the main verification surface for callers that build or traverse inadequacy lists.
