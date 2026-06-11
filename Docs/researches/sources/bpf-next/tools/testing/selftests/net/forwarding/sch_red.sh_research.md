# Research: sources/bpf-next/tools/testing/selftests/net/forwarding/sch_red.sh

Source group: `group-004644-6a76c242f0f2`
Grouped report: `Docs/researches/groups/group-004644-6a76c242f0f2_research.md`

## `sources/bpf-next/tools/testing/selftests/net/forwarding/sch_red.sh`
Purpose: tests RED and ECN behaviors, including early drop, ECN marking, `nodrop`, and qevent mirroring hooks.

Important symbols/configuration: topology uses one always-on TBF stream from `h1` to saturate `$swp3`, then extra traffic from `h2` builds backlog into RED under a root TBF. `install_qdisc()` installs RED with `min $BACKLOG max $((BACKLOG + 1)) probability 1`; helper routines measure backlog, marked packets, mirrored packets, and sustained rates.

Dependencies: `lib.sh`, tc qdisc/filter stats helpers, `mausezahn`, clsact/qevent support.

Integration role: stress-tests RED control behavior under a deterministic congestion setup.

Risks/study notes: many assertions rely on building queue depth near a target; because qdisc limits are internally rounded, the script explicitly accounts for approximation; mirrored qevent checks use a dummy `_drop_test` device.
