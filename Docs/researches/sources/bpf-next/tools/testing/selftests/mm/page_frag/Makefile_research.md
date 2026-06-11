# Research: sources/bpf-next/tools/testing/selftests/mm/page_frag/Makefile

Source group: `group-004635-be85ef8dd4af`
Grouped report: `Docs/researches/groups/group-004635-be85ef8dd4af_research.md`

## `sources/bpf-next/tools/testing/selftests/mm/page_frag/Makefile`
- Purpose/integration: minimal out-of-tree kbuild wrapper for building the `page_frag_test` kernel module from the selftests tree.
- Key points: `KDIR` defaults to the kernel root relative to the selftests directory or `$(O)`, `obj-m += page_frag_test.o`, and `all`/`clean` delegate to `make -C $(KDIR) M=$(PAGE_FRAG_TEST_DIR)`; risks/study notes: build behavior depends on the surrounding kernel tree layout rather than the usual user-space selftest harness.
