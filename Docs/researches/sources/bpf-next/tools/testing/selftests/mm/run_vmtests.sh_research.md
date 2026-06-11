# Research: sources/bpf-next/tools/testing/selftests/mm/run_vmtests.sh

Source group: `group-004636-d7b46983100b`
Grouped report: `Docs/researches/groups/group-004636-d7b46983100b_research.md`

## `sources/bpf-next/tools/testing/selftests/mm/run_vmtests.sh`
Purpose: top-level runner for MM selftests, category selection, TAP output, hugepage preparation, and environment setup/cleanup. Important mechanics are `test_selected`, `run_test`, `run_gup_matrix`, hugepage accounting via `/proc/meminfo` and `/proc/sys/vm/nr_hugepages`, architecture gating for high-VA tests, and the long category-to-binary dispatch table. Dependencies are root privileges for many branches, `bash`, `modprobe`, `sudo`, sysfs/procfs knobs, and all compiled selftest binaries/scripts in the directory. Risks/study notes: this script is the integration hub for CI and local bulk runs, but the documented `-d` option is not present in the `getopts` string, so destructive-test enabling appears broken from the command line.
