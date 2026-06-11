# Research: sources/bpf-next/tools/testing/selftests/mm/charge_reserved_hugetlb.sh

Source group: `group-004633-46255d57cf29`
Grouped report: `Docs/researches/groups/group-004633-46255d57cf29_research.md`

## `sources/bpf-next/tools/testing/selftests/mm/charge_reserved_hugetlb.sh`
Purpose: hugetlb cgroup charging test for reservation vs fault accounting across cgroup v1/v2, mapping modes, populate/write options, and multi-cgroup scenarios.

Important symbols/configuration: chooses accounting filenames based on `-cgroup-v2`; helpers `setup_cgroup`, `wait_for_*`, `write_hugetlbfs_and_get_usage`, `run_test`, `run_multiple_cgroup_test`; uses external `write_hugetlb_memory.sh`; loops over `populate`, `method`, `private`, `reserve`.

Dependencies: root, hugetlbfs mount, cgroup hugetlb controller, `/proc/sys/vm/nr_hugepages`, bash arithmetic, external helper script.

Integration role: system-level accounting validation for reserved hugepage charge behavior under different access methods.

Risks: mutates global cgroup and hugepage state; script currently has a `continue` inside the main nested loop that makes later test blocks unreachable; relies on asynchronous process log polling with `"DONE"` sentinel.

Study notes: the file encodes the intended accounting model explicitly: reservation usage and fault usage are tracked separately and compared before/after operations.
