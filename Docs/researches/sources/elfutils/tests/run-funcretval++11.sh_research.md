# Research: sources/elfutils/tests/run-funcretval++11.sh

Source group: `group-004726-e82729501ab1`
Grouped report: `Docs/researches/groups/group-004726-e82729501ab1_research.md`

## `sources/elfutils/tests/run-funcretval++11.sh`
- Purpose/integration: smoke test that `funcretval` can analyze the C++11 test binary successfully. Output is discarded, so the contract is successful execution.
- Risks/study notes: no ABI-location assertions, only non-failure. It complements stricter funcretval tests by covering a language mode/runtime combination.
