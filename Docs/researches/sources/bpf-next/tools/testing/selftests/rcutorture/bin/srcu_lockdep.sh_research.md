# Research: sources/bpf-next/tools/testing/selftests/rcutorture/bin/srcu_lockdep.sh

Source group: `group-004664-696fda081530`
Grouped report: `Docs/researches/groups/group-004664-696fda081530_research.md`

## `sources/bpf-next/tools/testing/selftests/rcutorture/bin/srcu_lockdep.sh`
Purpose: runs targeted SRCU lockdep scenarios and checks whether each run succeeds or fails according to expectation. It is an expectation-based regression harness, not a generic torture runner.

Important symbols/configuration: `--datestamp` redirects result placement; the main matrix uses `d`, `t`, `c` to build `rcutorture.test_srcu_lockdep` values, plus a second pass for mixed reader flavors (`0x1`, `0xf`). `nerrs` drives the final exit status.

Dependencies/integration: sources `functions.sh`, sets `RCUTORTURE`, prepends `bin` to `PATH`, and shells out to `tools/testing/selftests/rcutorture/bin/kvm.sh`. It moves `kvm.sh` output into `res/$ds/$val` and inspects `.config` plus `SRCU-P/console.log`.

Risks: it assumes `kvm.sh` produces `.config` in the current directory and a specific result tree layout. `mv "$T/kvm.sh.out" "$RCUTORTURE/res/$ds/$val"` relies on that destination already being a directory.

Study notes: the core contract is “some scenarios must fail”; this script encodes negative testing for lockdep detection, not just functional success. The error summarization deliberately scrapes `rcu_torture_init_srcu_lockdep` lines to preserve kernel-side reasoning.
