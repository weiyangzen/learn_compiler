# Research: sources/gcc/gcc/ipa-ref.h

## Purpose
This header defines GCC’s interprocedural reference record format. It gives callgraph and varpool code a shared representation for “who references whom”, what kind of reference it is, and how references are stored from both the referring and referred sides.

## Important APIs/Data Structures
- `enum ipa_ref_use`: classifies a reference as `IPA_REF_LOAD`, `IPA_REF_STORE`, `IPA_REF_ADDR`, or `IPA_REF_ALIAS`.
- `struct ipa_ref`: the core edge record, holding `referring`, `referred`, the originating `gimple *stmt`, `lto_stmt_uid`, `referred_index`, speculative-call metadata, and helper methods such as `remove_reference()`, `cannot_lead_to_return()`, `referring_ref_list()`, and `referred_ref_list()`.
- `struct ipa_ref_list`: owns two coordinated containers:
  - `references`: the actual `ipa_ref` objects stored on the referring symbol.
  - `referring`: pointers back to those records, indexed from the referred symbol.
- Inline helpers in `ipa_ref_list` encode structural invariants:
  - `first_reference()`
  - `first_referring()`
  - `first_alias()`
  - `last_alias()`
  - `has_aliases_p()`
  - `clear()`
  - `nreferences()`

## Control Flow
There is no pass logic in the header; its “control flow” is structural:
1. Producers create `ipa_ref` entries in a referring symbol’s `references` vector.
2. The referred symbol keeps back-pointers in `referring`, with `referred_index` linking each `ipa_ref` back to its slot.
3. Alias references are expected to stay grouped at the front of `referring`; `first_alias()` and `last_alias()` rely on that ordering.
4. Consumers traverse either side of the bipartite representation through the inline accessors.
5. Mutating operations such as `remove_reference()` are declared here and implemented in `ipa-ref.cc`.

## Dependencies
- Forward declarations tie the API to `cgraph_node`, `varpool_node`, and `symtab_node`.
- The fields assume GCC middle-end types like `gimple` and `vec`.
- The representation depends on every `symtab_node` having a `ref_list` member, which is not defined in this file but is required by the accessor methods.

## Integration Points
- `ipa-pure-const.cc` consumes `ipa_ref` entries to classify loads and stores during pure/const propagation.
- `ipa-reference.cc` iterates the same reference lists to build per-function static read/write summaries.
- Alias-aware symbol-table maintenance depends on the header’s alias ordering convention in `ipa_ref_list::referring`.
- LTO-related fields such as `lto_stmt_uid` and speculative-call fields make the structure usable across serialization and devirtualization-related workflows.

## Risks
- The dual-container design is compact but fragile: `references`, `referring`, and `referred_index` must remain synchronized.
- Alias references have a positional invariant rather than a separate container; code that breaks alias clustering will invalidate `first_alias()` and `last_alias()`.
- `speculative_id`, `use`, and `speculative` are bitfields, so incorrect packing assumptions would be hard to debug.
- `address_matters_p()` is declared but not defined in this subset, so consumers depend on behavior implemented elsewhere.

## Test/Build Signals
- The header has no standalone tests, but it encodes invariants exercised indirectly by IPA passes that walk or mutate symbol references.
- Small inline helpers and the dedicated `remove_reference()` declaration suggest the representation is on hot compiler paths and is expected to remain lightweight.
- The presence of LTO and speculative-call fields is a signal that both WPA/LTRANS and IPA callgraph maintenance depend on this contract compiling cleanly.
