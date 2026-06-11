# Research: sources/binutils-gdb/gas/listing.h

Source group: `group-000211-0b5a76daeb49`
Grouped report: `Docs/researches/groups/group-000211-0b5a76daeb49_research.md`

## `sources/binutils-gdb/gas/listing.h`
- Purpose: public interface for GAS listing support: source/macro-expanded listings, symbol listings, page formatting, and diagnostic annotations into listings.
- Important symbols/config: bitmask flags such as `LISTING_LISTING`, `LISTING_SYMBOLS`, `LISTING_MACEXP`, `LISTING_GINSN_SCFI`; `LISTING_DEFAULT` enables source, HLL, and symbols by default. `LISTING_SKIP_COND()` gates whether skipped conditional blocks appear.
- API surface: lifecycle/formatting hooks like `listing_newline`, `listing_file`, `listing_source_file`, `listing_source_line`, `listing_error`, `listing_warning`, `listing_print`, page/title sizing calls, and `listing_override_tail`.
- Dependencies/integration: consumed by parser and diagnostics code (`read.c`, `messages.c`) so listings stay aligned with current source line and warnings/errors.
- Build/config behavior: `NO_LISTING` compiles the feature away via macros mapping functions to no-ops or `s_ignore`, so callers can remain unconditional.
- Risks/study notes: behavior depends on global `listing` state and shared globals like `listing_tail` and `listing_lhs_width*`; flag interactions matter, especially `LISTING_MACEXP` for macro-expanded line emission.
