# Research: sources/coccinelle/tests/unbrace_spacingfailure.c

## Purpose
This file is a negative regression fixture for Coccinelle test coverage around unbrace spacingfailure. Its small, focused source shape gives the parser and semantic-patch engine a deterministic input for one matching or transformation scenario.

## Important APIs/data structures
Functions/entrypoints: mlxsw_sp_flower_parse_actions, LIST_HEAD, tcf_exts_has_actions, mlxsw_sp_acl_rulei_act_count, tcf_exts_to_list, list_for_each_entry. Types/structural names: mlxsw_sp, mlxsw_sp_acl_block, mlxsw_sp_acl_rule_info, tcf_exts, netlink_ext_ack, tc_action.

## Control flow
The fixture executes through a minimal code path built around mlxsw_sp_flower_parse_actions, LIST_HEAD, tcf_exts_has_actions, mlxsw_sp_acl_rulei_act_count, tcf_exts_to_list. Conditional constructs provide branching points that are typically used to test statement selection, metavariable scope, or patch placement. In the harness, the effective flow is parse -> semantic match/rewrite -> compare against expected success or failure behavior.

## Dependencies
There are no explicit local file dependencies in the source; the main dependency is the Coccinelle parser and regression harness that consumes it.

## Integration points
Acts as a fixture for the `sources/coccinelle/tests` regression harness, so semantic-patch rules can match, reject, or rewrite this syntax shape. The callable surface centered on mlxsw_sp_flower_parse_actions, LIST_HEAD, tcf_exts_has_actions, mlxsw_sp_acl_rulei_act_count gives transformation rules stable anchors for matching.

## Risks
The filename marks this as a negative or formatting-sensitive fixture, so harmless whitespace or parser-normalization changes can flip the expected outcome.

## Test/build signals
Primary signal is whether the Coccinelle test harness can parse and match this fixture in the intended way; these files are generally not standalone production code. If compiled at all, successful preprocessing is a weaker signal than the expected semantic-patch diff because many fixtures omit full type definitions or external declarations. The `_failure` or `_spacingfailure` suffix suggests the expected result is parser rejection or mismatch preservation rather than successful rewrite output.
