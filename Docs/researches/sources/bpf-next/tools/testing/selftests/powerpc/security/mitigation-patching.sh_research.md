# Research: sources/bpf-next/tools/testing/selftests/powerpc/security/mitigation-patching.sh

Source group: `group-004662-6cfa224705d9`
Grouped report: `Docs/researches/groups/group-004662-6cfa224705d9_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/security/mitigation-patching.sh`
Purpose: stress script that repeatedly flips multiple PowerPC mitigation debugfs knobs while optionally running memory stress, then checks the kernel did not newly taint. Important behavior: background `do_one()` loops for `barrier_nospec`, `stf_barrier`, `count_cache_flush`, `rfi_flush`, `entry_flush`, `uaccess_flush`, and optional `stress-ng`/`stress`. Integration role: concurrency stress around mitigation patching paths rather than direct correctness measurement. Risks/study notes: requires writable debugfs and may perturb system-wide security settings during the run; background jobs all touch global kernel knobs without serialization.
