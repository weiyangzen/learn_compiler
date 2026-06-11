# Research: sources/bpf-next/tools/testing/selftests/resctrl/cat_test.c

Source group: `group-004664-696fda081530`
Grouped report: `Docs/researches/groups/group-004664-696fda081530_research.md`

## `sources/bpf-next/tools/testing/selftests/resctrl/cat_test.c`
Purpose: implements CAT validation by shrinking CBM masks, running a cache-touch workload, and checking that LLC misses rise as cache allocation shrinks. It also tests non-contiguous CBM support.

Important symbols/configuration: `NUM_OF_RUNS=5`, `MIN_DIFF_PERCENT_PER_BIT=1`, result file `result_cat`. `cat_test()` performs repeated schemata rewrites and perf measurements; `check_results()` consumes the generated result file in groups of five runs per mask.

Dependencies/integration: uses many helpers from `resctrl.h`/`cache.c`/`resctrlfs.c`: affinity pinning, buffer allocation, schemata writes, CBM discovery, vendor detection, and perf measurement. Exposes three `struct resctrl_test` instances: `l3_cat_test`, `l3_noncont_cat_test`, `l2_noncont_cat_test`.

Risks: result parsing assumes token index 3 always holds the LLC value. `noncont_cat_run_test()` uses `return !ret == !sparse_masks;`, which is compact but opaque and easy to misread.

Study notes: the CAT test logic is half workload generation, half file-based post-analysis. The non-contiguous CBM checks compare kernel-advertised `sparse_masks` support against architectural capability from CPUID or vendor rules.
