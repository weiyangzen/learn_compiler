# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/test_sysctl.c

Source group: `group-004588-2d7aae2a85ac`
Grouped report: `Docs/researches/groups/group-004588-2d7aae2a85ac_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/test_sysctl.c`
- Purpose: large table-driven cgroup-sysctl test suite covering manual instruction programs, helper semantics, parser helpers (`strtoul`/`strtol`), load/attach rejection, and object-file based policies.
- Key symbols: `struct sysctl_test` with inline `insns`, attach type, sysctl path, access mode, expected result state; helper routines `probe_prog_length()`, `fixup_sysctl_value()`, `load_sysctl_prog_*()`, `access_sysctl()`, `run_test_case()`.
- Execution path: each case either loads inline bytecode with verifier logs or loads `test_sysctl_prog.bpf.o`, optionally patches immediate values from the live sysctl file, attaches to a cgroup, performs read/write access on `/proc/sys/...`, and classifies result as `LOAD_REJECT`, `ATTACH_REJECT`, `OP_EPERM`, or `SUCCESS`.
- Dependencies/integration: depends on `cgroup_helpers.h`, direct BPF instruction macros, cgroup attach API, and live kernel sysctl behavior.
- Risks/study notes: this file is a rich ABI/helper reference because it encodes exact helper call conventions and expected errno behavior; some cases depend on current sysctl contents or kernel support for specific helpers.
