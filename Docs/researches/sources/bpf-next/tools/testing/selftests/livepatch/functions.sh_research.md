# Research: sources/bpf-next/tools/testing/selftests/livepatch/functions.sh

Source group: `group-004632-16a88508295e`
Grouped report: `Docs/researches/groups/group-004632-16a88508295e_research.md`

## `sources/bpf-next/tools/testing/selftests/livepatch/functions.sh`
- Purpose: shared shell library for livepatch tests: environment checks, sysfs/debug/tracing setup, module load/unload helpers, dmesg-based assertions, and tracing utilities.
- Key symbols: `setup_config`, `load_mod`, `load_lp`, `disable_lp`, `check_result`, `trace_function`, `check_sysfs_*`; `MAX_RETRIES` and `loop_until()` provide polling.
- Dependencies: root privileges, `/dev/kmsg`, `sysctl`, debugfs/tracingfs, `modinfo`, `insmod`, `rmmod`, `dmesg`, `awk`, `sed`, kernel livepatch sysfs layout.
- Integration role: this is the core harness for all shell-based livepatch tests; expected outputs in scripts are matched against kernel logs captured after a unique canary line.
- Risks/study notes: heavy reliance on exact dmesg text makes tests sensitive to kernel log wording changes. `check_result()` filters timestamps and taint chatter but still assumes ordered, stable messages.
