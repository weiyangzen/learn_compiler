# Research: sources/bpf-next/tools/testing/selftests/mm/split_huge_page_test.c

Source group: `group-004636-d7b46983100b`
Grouped report: `Docs/researches/groups/group-004636-d7b46983100b_research.md`

## `sources/bpf-next/tools/testing/selftests/mm/split_huge_page_test.c`
Purpose: extensive test driver for splitting anonymous THPs, PTE-mapped THPs, file-backed THPs, and large pagecache folios via debugfs `/sys/kernel/debug/split_huge_pages`. Key logic includes folio-order inspection (`is_backed_by_folio`, `gather_after_split_folio_orders`, `check_after_split_folio_orders`), debugfs command formatting (`PID_FMT`, `PID_FMT_OFFSET`, `PATH_FMT`), and scenario functions such as `split_pmd_thp_to_order()`, `split_pte_mapped_thp()`, `split_file_backed_thp()`, and `split_thp_in_pagecache_to_order_at()`. Dependencies are `vm_util.h`, `thp_settings.h`, `/proc/self/pagemap`, `/proc/kpageflags`, debugfs, tmpfs/XFS-backed filesystems, and root privileges. Study notes: this is a deep folio/THP regression suite with explicit after-split order accounting; it is one of the clearest visible specs for how split requests are encoded into the debugfs ABI.
