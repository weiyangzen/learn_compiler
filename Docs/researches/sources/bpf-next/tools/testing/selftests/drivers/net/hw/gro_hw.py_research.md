# Research: sources/bpf-next/tools/testing/selftests/drivers/net/hw/gro_hw.py

Source group: `group-004609-a980924a4f5d`
Grouped report: `Docs/researches/groups/group-004609-a980924a4f5d_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/hw/gro_hw.py`
Purpose: HW-GRO-focused tests that verify queue statistics and packet ordering rather than protocol-level coalescing rules. Important pieces are queue isolation (`_setup_isolated_queue`), HW GRO enablement with the generic-XDP workaround (`_setup_hw_gro`), external `gro` helper execution (`_run_gro_test`), qstats validation (`_check_gro_stats`), and variants for different flow counts in `test_gro_order`. Risk/study note: ordering checks are intentionally strict and can fail on benign network reordering fabrics.
