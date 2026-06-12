# Research: sources/gcc/gcc/opt-suggestions.h

## Purpose
Declares the driver-facing API for option suggestion and completion support.

## Important APIs/data structures
- `class option_proposer` with:
  - `suggest_option(const char *)`
  - `suggest_completion(const char *)`
  - `get_completions(const char *, auto_string_vec &)`
  - private `build_option_suggestions(const char *)`
- `m_option_suggestions`: cached vector of suggestion strings owned by the instance.

## Control flow
The header itself contains only simple inline construction and declarations. The intended usage is to instantiate an `option_proposer`, ask for a suggestion or completion set, and let the implementation lazily build the candidate cache on first use.

## Dependencies
- Requires `auto_string_vec` and related option metadata types at include sites.
- Used by the driver and completion logic.

## Integration points
This is the stable interface layer over `opt-suggestions.cc`. It makes the proposer reusable by both the unrecognized-option path and the shell-completion path while keeping candidate-building details private.

## Risks
- The cache ownership model is manual (`auto_string_vec *` plus destructor), so lifecycle assumptions matter.
- The API surface is intentionally narrow; any need for incremental refresh or target-state invalidation would require extension.

## Test/build signals
Compile-time signal comes from consumers linking cleanly against the implementation. Behavioral validation is indirect through `opt-suggestions.cc` selftests and driver/completion integration.
