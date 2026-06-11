# Research: sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/filters/flower.json

Source group: `group-004670-ed4ad5159000`
Grouped report: `Docs/researches/groups/group-004670-ed4ad5159000_research.md`

## `sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/filters/flower.json`
- Purpose: stress and concurrency coverage for the `flower` classifier, plus a small set of single-filter behavioral checks.
- Important fields/config: uses `$DEV2`, `$BATCH_DIR`, `$BATCH_FILE`, helper scripts `tdc_multibatch.py` and `tdc_batch.py`, and parallel execution through `xargs -P`; categories explicitly include `concurrency` for the large-scale cases.
- Coverage focus: add/delete/replace of 100k to 1M flower filters, concurrent replace/delete over the same range, mixed add/delete and replace/delete from the same table, max-handle insertion, duplicate-key rejection, terse dump (`-br`) behavior, and shared-action fanout to 1M filters.
- Dependencies/integration role: this file tests scaling behavior and race handling across tc batch mode, external batch generators, filter-table locking, and action reference sharing; it is the strongest harness-level integration file in the subset.
- Risks and study notes: these cases are highly environment-sensitive because they assume large memory/time budgets and stable parallelism; one concurrent delete test explicitly expects shell exit `123`, signaling partial per-command failures from parallel deletion even when final kernel state is correct.
