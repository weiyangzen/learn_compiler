# Research: sources/bpf-next/tools/testing/selftests/rcutorture/bin/jitter.sh

Source group: `group-004663-bfe726ab3b5c`
Grouped report: `Docs/researches/groups/group-004663-bfe726ab3b5c_research.md`

## `sources/bpf-next/tools/testing/selftests/rcutorture/bin/jitter.sh`
- Purpose: background workload generator that injects randomized sleep/spin jitter on random CPUs during test runs.
- Important symbols: stop file `$jittering`, random CPU selection from sysfs online CPUs plus non-hotpluggable CPUs, `taskset -c -p`, and `timecheck()` for microsecond-ish spin duration.
- Dependencies/integration: launched by `jitterstart.sh` and referenced via `TORTURE_JITTER_START/STOP`.
- Risks/study notes: coarse timing and repeated `date`/`awk` calls make it noisy but not precise; it exits when the sentinel file disappears.
