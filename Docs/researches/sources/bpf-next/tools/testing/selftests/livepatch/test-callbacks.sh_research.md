# Research: sources/bpf-next/tools/testing/selftests/livepatch/test-callbacks.sh

Source group: `group-004632-16a88508295e`
Grouped report: `Docs/researches/groups/group-004632-16a88508295e_research.md`

## `sources/bpf-next/tools/testing/selftests/livepatch/test-callbacks.sh`
- Purpose: scenario-driven test suite for livepatch pre/post patch and unpatch callbacks across target-module load/unload ordering, callback failure injection, busy transitions, multiple patches, and atomic replace.
- Key symbols: module names `test_klp_callbacks_*`; `pre_patch_ret` parameter drives injected callback failure; `check_result` strings document expected kernel event sequence.
- Dependencies: `functions.sh` helpers and the corresponding test modules.
- Integration role: acts as the behavioral spec for callback semantics in the livepatch core.
- Risks/study notes: strongest value is in the expected dmesg transcripts, which capture subtle callback timing differences for `module_coming`, `module_going`, stalled transitions, and replace behavior.
