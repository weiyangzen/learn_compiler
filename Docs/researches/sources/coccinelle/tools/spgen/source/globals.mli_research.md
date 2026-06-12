# Research: sources/coccinelle/tools/spgen/source/globals.mli

## Purpose
Exposes the mutable configuration entry points and shared helper utilities that define `spgen`’s naming and formatting behavior.

## Important APIs/Data Structures
- Initialization via `init`
- Name accessors and derived-name helpers
- Dependency helpers `key_virtuals`, `add_patch_dependency`, `add_context_dependency`
- Rule helpers `extract_line`, `check_rule`, `generate_rule`
- Formatting helpers `pre_split`, `pre_split_opt`, `concat_limit_width`

## Control Flow
The interface separates one-time setup (`init`) from the rest of the helper surface used during parsing and generation.

## Dependencies
Signatures tie into `Ast_cocci` dependency types and raw strings.

## Integration Points
This is the shared contract for `user_input`, `rule_header`, `spgen`, `file_transform`, and other generators.

## Risks
The abstract contract does not expose mutable refs directly, but all callers still depend on correct initialization order before generation starts.

## Test/Build Signals
Build success of the many dependent modules is the immediate signal that the shared helper API remains compatible.
