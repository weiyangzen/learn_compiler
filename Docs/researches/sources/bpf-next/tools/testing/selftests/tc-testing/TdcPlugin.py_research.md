# Research: sources/bpf-next/tools/testing/selftests/tc-testing/TdcPlugin.py

Source group: `group-004668-278fd968f7ef`
Grouped report: `Docs/researches/groups/group-004668-278fd968f7ef_research.md`

## `sources/bpf-next/tools/testing/selftests/tc-testing/TdcPlugin.py`
Purpose: base plugin API for the tc test driver controller. Important symbols/config: lifecycle hooks `pre_suite/post_suite/pre_case/post_case/pre_execute/post_execute`, `adjust_command()`, `add_args()`, and `check_args()`; verbose logging uses `self.sub_class`. Dependencies/integration: subclassed by plugins in `plugin-lib/`, with mutable `args`, `caseinfo`, and `test_skip` attached during execution. Risks/study notes: default implementation is mostly no-op scaffolding; command adjustment is stage-based and order-sensitive in subclasses.
