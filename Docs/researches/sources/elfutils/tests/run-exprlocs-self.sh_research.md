# Research: sources/elfutils/tests/run-exprlocs-self.sh

Source group: `group-004726-e82729501ab1`
Grouped report: `Docs/researches/groups/group-004726-e82729501ab1_research.md`

## `sources/elfutils/tests/run-exprlocs-self.sh`
- Purpose/integration: self-hosted smoke test for `varlocs --exprlocs -e`, mainly intended to surface crashes, assertions, or leaks under valgrind. It does not validate semantic output.
- Risks/study notes: intentionally weak as a functional test, strong as a survivability test. The unavailable `testrun_on_self_quiet` hides which self artifacts are exercised.
