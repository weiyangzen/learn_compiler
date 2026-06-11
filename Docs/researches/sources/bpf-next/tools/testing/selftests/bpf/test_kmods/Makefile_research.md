# Research: sources/bpf-next/tools/testing/selftests/bpf/test_kmods/Makefile

Source group: `group-004603-0a7561217914`
Grouped report: `Docs/researches/groups/group-004603-0a7561217914_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/test_kmods/Makefile`
- **Purpose:** Kbuild wrapper for selftest kernel modules.
- **Key symbols/config:** `MODULES` list, `obj-m` expansion, `KDIR` default, special include path for `bpf_testmod.o`.
- **Dependencies/integration/risk notes:** Integrates with out-of-tree module build via `make -C $(KDIR) M=$(TEST_KMOD_DIR) modules`.
