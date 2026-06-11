# Research: sources/bpf-next/tools/testing/selftests/powerpc/nx-gzip/gzip_vas.c

Source group: `group-004660-6bda4b28e732`
Grouped report: `Docs/researches/groups/group-004660-6bda4b28e732_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/nx-gzip/gzip_vas.c`
Shared runtime for submitting NX gzip jobs over VAS: `nx_function_begin/end()` open `/dev/crypto/nx-gzip`, issue `VAS_TX_WIN_OPEN`, map the paste area, and `nxu_submit_job()` performs `copy`/`paste`, waits for CSB validity, and cooperates with SIGSEGV-driven page-fault recovery. Important symbols are `struct nx_handle`, `nx_wait_for_csb()`, `nx_fault_storage_address`, and `nxu_touch_pages()`; risks are manual polling, signal-global fault state, and tricky lifetime handling around mapped paste windows.
