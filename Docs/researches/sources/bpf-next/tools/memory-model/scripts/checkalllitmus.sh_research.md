# Research: sources/bpf-next/tools/memory-model/scripts/checkalllitmus.sh

Source group: `group-004430-7b1fd952778e`
Grouped report: `Docs/researches/groups/group-004430-7b1fd952778e_research.md`

## `sources/bpf-next/tools/memory-model/scripts/checkalllitmus.sh`
Purpose: batch runner for LKMM `.litmus` tests that compares observed Herd results against each test’s embedded expected result and writes `.out` files. Important symbols/configuration: sources `scripts/parseargs.sh`, uses `LKMM_DESTDIR` and `LKMM_HW_MAP_FILE`, iterates `litmus-tests/*.litmus`, and delegates to `scripts/simpletest.sh` / `scripts/checklitmus.sh`. Dependencies/integration: operational glue for the memory-model test suite, intended to run from the memory-model directory. Risks/study notes: execution is sequential, not parallel; hardware-mode runs intentionally skip complex synchronization tests via `simpletest.sh`.
