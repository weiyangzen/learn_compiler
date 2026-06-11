# Research: sources/bpf-next/tools/testing/selftests/tc-testing/tdc.sh

Source group: `group-004672-b7eb264ed04c`
Grouped report: `Docs/researches/groups/group-004672-b7eb264ed04c_research.md`

## `sources/bpf-next/tools/testing/selftests/tc-testing/tdc.sh`
Purpose: shell wrapper that preloads a large set of tc action/classifier/qdisc modules and then launches `tdc.py` with parallelism equal to `nproc`. Important symbol is `try_modprobe`, which uses `modprobe -q -R` to probe availability before loading. Integration role: convenient entrypoint for running the tc selftest suite in an environment where kernel modules may or may not exist. Risks/study notes: it intentionally tolerates missing modules, so absent coverage can silently downgrade the executed suite rather than fail fast.
