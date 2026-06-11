# Research: sources/bpf-next/tools/testing/selftests/ublk/test_shmemzc_01.sh

Source group: `group-004674-4264fa513ac2`
Grouped report: `Docs/researches/groups/group-004674-4264fa513ac2_research.md`

## `sources/bpf-next/tools/testing/selftests/ublk/test_shmemzc_01.sh`
Purpose: selftest for `ublk` shared-memory zero-copy on a `null` target using a hugetlbfs-backed shared buffer. Important flow: source `test_common.sh`, gate on `fio` and `hugetlbfs`, raise `/proc/sys/vm/nr_hugepages`, mount hugetlbfs, `fallocate` a 4 MiB file, create device with `_add_ublk_dev -t null --shmem_zc --htlb "$HTLB_FILE"`, then run `fio` with `--mem=mmaphuge:` against `/dev/ublkb${dev_id}`. Integration role: validates PFN-matched shared pages between server and fio without fd-passing. Risks/study notes: mutates global hugepage state, requires mount privileges, and cleanup ordering matters because `_ublk_del_dev` must run before removing the hugetlb mapping.
