# Research: sources/babeltrace/m4/ae_config_feature.m4

Source group: `group-000007-6c2698305235`
Grouped report: `Docs/researches/groups/group-000007-6c2698305235_research.md`

## `sources/babeltrace/m4/ae_config_feature.m4`
- Purpose: wraps `AC_ARG_ENABLE` with a 3-state feature model (`yes`/`no`/undefined) and configurable defaults. Core macros: `AE_FEATURE`, `AE_FEATURE_DEFAULT_ENABLE`, `AE_FEATURE_DEFAULT_DISABLE`, `AE_FEATURE_ENABLE`, `AE_FEATURE_DISABLE`, plus predicate helpers like `AE_IF_FEATURE_ENABLED`.
- Dependencies/integration: relies on Autoconf/M4 primitives (`AC_DEFUN`, `AS_IF`, `AS_HELP_STRING`, `patsubst`, `m4_pushdef`). Intended for `configure.ac` feature gating and `AM_CONDITIONAL` checks through `AE_IS_FEATURE_ENABLED`.
- Risks/study notes: default-state handling is subtle because macros mutate global M4 definitions (`ae_feature_default_arg`, `ae_feature_default_switch`); call order matters, especially documented override-before-definition requirement. Generated shell vars normalize `-` to `_`, so feature naming collisions deserve attention.
