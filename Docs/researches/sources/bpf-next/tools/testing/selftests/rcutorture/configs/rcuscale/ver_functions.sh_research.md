# Research: sources/bpf-next/tools/testing/selftests/rcutorture/configs/rcuscale/ver_functions.sh

Source group: `group-004664-696fda081530`
Grouped report: `Docs/researches/groups/group-004664-696fda081530_research.md`

## `sources/bpf-next/tools/testing/selftests/rcutorture/configs/rcuscale/ver_functions.sh`
Purpose: minimal rcuscale bootarg builder. It only adds rcuscale shutdown and verbosity policy.

Important symbols/configuration: `per_version_boot_params()` emits `rcuscale.shutdown_secs=$3`, `rcuscale.verbose=0`, then appends caller-supplied bootargs. No conditional logic is present.

Dependencies/integration: intended to be sourced by higher-level rcutorture scripts that pass existing bootargs/config paths.

Risks: because it omits any validation or deduplication, caller-supplied parameters can override or duplicate emitted ones.

Study notes: compared with `rcu`/`lock`/`scf`, scale suites are treated as simpler load generators with quiet output.
