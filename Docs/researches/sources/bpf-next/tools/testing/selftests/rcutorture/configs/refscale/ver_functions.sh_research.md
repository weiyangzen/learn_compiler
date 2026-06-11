# Research: sources/bpf-next/tools/testing/selftests/rcutorture/configs/refscale/ver_functions.sh

Source group: `group-004664-696fda081530`
Grouped report: `Docs/researches/groups/group-004664-696fda081530_research.md`

## `sources/bpf-next/tools/testing/selftests/rcutorture/configs/refscale/ver_functions.sh`
Purpose: refscale-specific companion to rcuscale’s helper, adding only shutdown and verbosity arguments.

Important symbols/configuration: `per_version_boot_params()` emits `refscale.shutdown_secs=$3`, `refscale.verbose=0`, and caller bootargs.

Dependencies/integration: same sourcing/invocation pattern as the other `ver_functions.sh` files.

Risks: same duplicate/override caveat as `rcuscale/ver_functions.sh`.

Study notes: refscale and rcuscale visibly share the same policy shape, suggesting the distinction lives in kernel-side suite code rather than shell orchestration.
