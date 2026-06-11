# Research: sources/babeltrace/src/argpar/argpar.h

Source group: `group-000007-6c2698305235`
Grouped report: `Docs/researches/groups/group-000007-6c2698305235_research.md`

## `sources/babeltrace/src/argpar/argpar.h`
- Purpose: public C API for `argpar`, heavily documented with Doxygen comments and usage examples.
- Important symbols: `argpar_opt_descr_t`, `ARGPAR_OPT_DESCR_SENTINEL`, item/error/iterator opaque types, status enums, accessors, destroy helpers, and `ARGPAR_NOEXCEPT`/`ARGPAR_ITEM_DESTROY_AND_RESET`.
- Dependencies/integration: C/C++ compatible header, intended as the stable surface for the C implementation and for the C++ wrapper. Lifetime/ownership rules are spelled out clearly and are central to correct embedding.
- Risks/study notes: API contract depends on caller keeping `argv` and descriptor storage alive while items/errors exist. No end-of-options escape beyond literal `--` being a non-option.
