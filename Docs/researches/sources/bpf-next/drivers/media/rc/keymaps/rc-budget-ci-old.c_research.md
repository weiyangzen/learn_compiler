# Research: sources/bpf-next/drivers/media/rc/keymaps/rc-budget-ci-old.c

Source group: `group-002231-04eb94b51daf`
Grouped report: `Docs/researches/groups/group-002231-04eb94b51daf_research.md`

## `sources/bpf-next/drivers/media/rc/keymaps/rc-budget-ci-old.c`
- Purpose: legacy “middle of the road” keymap spanning multiple similar remotes.
- Important symbols: `budget_ci_old[]`, `budget_ci_old_map`, `RC_PROTO_UNKNOWN`, `RC_MAP_BUDGET_CI_OLD`.
- Dependencies/integration: RC-core map module.
- Risks/study notes: comments explicitly admit compromises between Zenith and Hauppauge variants, so one visible risk is behavioral mismatch for some bundled remotes.
