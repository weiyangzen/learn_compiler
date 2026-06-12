# Research: sources/bison/src/InadequacyList.c

- Purpose: Provides the concrete allocation, destruction, and small-query logic for IELR inadequacy list nodes representing conflicts.
- Important APIs/data structures: Definitions of `ContributionIndex__none` and `ContributionIndex__error_action`; implementations of `InadequacyList__new_conflict`, `InadequacyList__delete`, `InadequacyList__getShiftContributionIndex`, `InadequacyList__getContributionToken`, and `InadequacyList__prependTo`.
- Control flow: `InadequacyList__new_conflict` allocates a node, assigns a monotonic ID from `node_count`, counts active contributions via `bitset_count`, and stores the manifesting state, token, and action bitset; deletion walks the linked list and frees each action bitset before freeing the node.
- Dependencies: `InadequacyList.h`, `intprops.h`, and the `state` layout for `manifestingState->reductions->num`.
- Integration points: The last bit position in the `actions` bitset is interpreted as the shift contribution slot, which is later consumed by `AnnotationList__computeDominantContribution`.
- Risks: The module assumes the passed `actions` bitset size is exactly `reductions->num + 1`; ID assignment depends on the caller preserving `node_count` continuity, and overflow is treated as an internal invariant failure.
- Test/build signals: Uses `INT_ADD_WRAPV` plus `aver(false)` to catch ID overflow and asserts contribution index bounds before returning the associated token.
