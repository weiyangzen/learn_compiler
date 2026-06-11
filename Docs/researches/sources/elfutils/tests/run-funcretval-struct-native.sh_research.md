# Research: sources/elfutils/tests/run-funcretval-struct-native.sh

Source group: `group-004726-e82729501ab1`
Grouped report: `Docs/researches/groups/group-004726-e82729501ab1_research.md`

## `sources/elfutils/tests/run-funcretval-struct-native.sh`
- Purpose/integration: smoke test for struct return-value analysis on the native build target using `funcretval_test_struct`. The comment explicitly says native ABI representation is not predetermined here.
- Risks/study notes: intentionally avoids golden output because native ABI varies. Useful for portability/buildbot coverage, weak for precise regression detection.
