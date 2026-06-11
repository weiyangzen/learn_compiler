# Research: sources/bpf-next/tools/testing/selftests/mm/test_page_frag.sh

Source group: `group-004636-d7b46983100b`
Grouped report: `Docs/researches/groups/group-004636-d7b46983100b_research.md`

## `sources/bpf-next/tools/testing/selftests/mm/test_page_frag.sh`
Purpose: kernel-module wrapper for page fragment allocator correctness/performance tests. Important configuration is `DRIVER=./page_frag/page_frag_test.ko`, CPU selection from `/proc/cpuinfo`, preset parameter sets for smoke/aligned/nonaligned modes, and manual parameter validation by parsing `modinfo`. Dependencies are root, `insmod`, `dmesg`, the built test module, and module parameters exposed by `page_frag_test`. Study notes: unlike many wrappers it treats dmesg text as the failure oracle (`page_frag_test failed:`), so log format is part of the implicit contract.
