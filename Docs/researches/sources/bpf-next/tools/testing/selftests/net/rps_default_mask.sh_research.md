# Research: sources/bpf-next/tools/testing/selftests/net/rps_default_mask.sh

Source group: `group-004652-9897665beafc`
Grouped report: `Docs/researches/groups/group-004652-9897665beafc_research.md`

## `sources/bpf-next/tools/testing/selftests/net/rps_default_mask.sh`
- Purpose and role: verifies how `net.core.rps_default_mask` is inherited and applied across the initial namespace, child namespaces, and newly created devices.
- Important symbols and dependencies: saved `INITIAL_RPS_DEFAULT_MASK`, `setup()`/`cleanup()`, `chk_rps()` comparing `/sys/class/net/.../rps_cpus`, and a scripted sequence that mutates the sysctl in parent and child namespaces while creating veth pairs.
- Risks and study notes: assumes more than two CPUs and reads mask files numerically after stripping commas, so interpretation depends on kernel mask formatting. It mutates a global sysctl and relies on trap-based restoration.
