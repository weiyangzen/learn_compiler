# Research: sources/bpf-next/tools/testing/selftests/damon/damos_quota_goal.py

Source group: `group-004608-68bb70c93ffc`
Grouped report: `Docs/researches/groups/group-004608-68bb70c93ffc_research.md`

## `sources/bpf-next/tools/testing/selftests/damon/damos_quota_goal.py`
Purpose: tests quota-goal tuning by modifying `current_value` for a `user_input` goal and observing `effective_bytes` move in the expected direction. Important symbols: `DamosQuotaGoal(metric=user_input)`, `commit_schemes_quota_goals()`, `update_schemes_effective_quotas()`, and the score sequence `[0, 15000, 5000, 18000]`. Dependencies: `_damon_sysfs`, `./access_memory`, DAMON quota-goal support. Integration role: exercises online control updates separate from full context commits. Risks: relies on relative direction of change, not exact amounts; no explicit stop/wait cleanup; typo in error message (“efective”). Study notes: the test encodes the policy expectation “below target should increase effective quota, above target should decrease it.”
