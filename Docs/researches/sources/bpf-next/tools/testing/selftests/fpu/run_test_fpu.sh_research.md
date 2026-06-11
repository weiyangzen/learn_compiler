# Research: sources/bpf-next/tools/testing/selftests/fpu/run_test_fpu.sh

Source group: `group-004616-2603ebd6e391`
Grouped report: `Docs/researches/groups/group-004616-2603ebd6e391_research.md`

## `sources/bpf-next/tools/testing/selftests/fpu/run_test_fpu.sh`
Purpose: root-only runner that loads the `test_fpu` kernel module, mounts debugfs if needed, and stresses `test_fpu` across CPUs.

Important symbols/configuration: checks `modprobe`/`modinfo`, derives `NR_CPUS`, runs `./test_fpu` 1000 times per CPU in background loops, then unloads the module.

Dependencies: root, `test_fpu` module, debugfs, `test_fpu` binary.

Integration role: stress harness around the single binary test.

Risks: spawns a large number of concurrent background processes and does not `wait` before `rmmod test_fpu`; that makes teardown timing fragile and could race with running tests.

Study notes: this is more of a stress driver than a TAP/kselftest-style result aggregator.
