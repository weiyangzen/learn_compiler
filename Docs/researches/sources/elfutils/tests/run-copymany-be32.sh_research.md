# Research: sources/elfutils/tests/run-copymany-be32.sh

Source group: `group-004725-c574d30141c7`
Grouped report: `Docs/researches/groups/group-004725-c574d30141c7_research.md`

## `sources/elfutils/tests/run-copymany-be32.sh`
Purpose: wrapper over `test-copymany-subr.sh` to stress repeated copy/addsection operations on big-endian 32-bit REL and non-REL fixtures. Important symbol is `test_copy_and_add`, sourced from the helper, and the script re-runs it on both original and `.copy` outputs. Integration role is iterative mutation coverage for a specific ABI slice. Risk: helper-defined logic is hidden, and this script mainly defines fixture choice.
