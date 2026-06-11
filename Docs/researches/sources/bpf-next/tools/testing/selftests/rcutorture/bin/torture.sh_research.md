# Research: sources/bpf-next/tools/testing/selftests/rcutorture/bin/torture.sh

Source group: `group-004664-696fda081530`
Grouped report: `Docs/researches/groups/group-004664-696fda081530_research.md`

## `sources/bpf-next/tools/testing/selftests/rcutorture/bin/torture.sh`
Purpose: top-level orchestration script for many RCU-related overnight/selftest workloads, including build-only checks, `kvm.sh` runs, result summarization, and result-directory post-processing. This is the central scheduler for the visible `rcutorture` shell subset.

Important symbols/configuration: numerous `do_*` toggles gate suites (`rcutorture`, `locktorture`, `scftorture`, `rcuscale`, `refscale`, `kvfree`, `rt`, `srcu_lockdep`, `rcu_rust`, `clocksourcewd`). CPU budgeting is derived from `identify_qemu_vcpus`, with separate build, scale, and compression concurrency knobs. `torture_one` and `torture_set` are the key execution abstractions.

Dependencies/integration: sources `functions.sh`; delegates to `kvm.sh`, `kvm-again.sh`, `srcu_lockdep.sh`, `mktestid.sh`, `kcsan-collapse.sh`, GNU `make`, and `kunit.py`. It also introspects kernel source files `kernel/rcu/refscale.c` and `kernel/rcu/rcuscale.c` to enumerate scale primitive names.

Risks: extensive reliance on shell globals makes control flow stateful and fragile. Result parsing depends on emitted `Results directory:` lines, and compression/linking logic for `vmlinux.xz` assumes specific directory shapes for KASAN/KCSAN reruns.

Study notes: two notable patterns are reuse of the first `refscale`/`rcuscale` build via `kvm-again.sh`, and the “normal/KASAN/KCSAN” fan-out inside `torture_set`. The script also treats “all bugs were KCSAN failures” as a softer outcome than other failures.
