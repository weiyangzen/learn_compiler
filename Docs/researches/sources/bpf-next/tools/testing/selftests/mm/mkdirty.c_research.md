# Research: sources/bpf-next/tools/testing/selftests/mm/mkdirty.c

Source group: `group-004635-be85ef8dd4af`
Grouped report: `Docs/researches/groups/group-004635-be85ef8dd4af_research.md`

## `sources/bpf-next/tools/testing/selftests/mm/mkdirty.c`
- Purpose/integration: verifies that kernel operations which may mark PTEs/PMDs dirty do not accidentally make a read-only mapping writable.
- Key points: `do_test_write_sigsegv()` is the invariant checker, while individual cases trigger dirty-bit setting via `/proc/self/mem` writes, page migration with `mbind(MPOL_MF_MOVE)`, THP PTE splitting, and `UFFDIO_COPY`; dependencies are `vm_util.h` pagemap helpers, optional `userfaultfd`, THP detection via `read_pmd_pagesize()`, and signal handling; risks/study notes: feature availability is kernel-config dependent, and the test’s correctness hinges on catching a post-event `SIGSEGV` without altering the original byte.
