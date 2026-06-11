# Research: sources/bpf-next/tools/testing/selftests/net/in_netns.sh

Source group: `group-004646-afe0061f8e4d`
Grouped report: `Docs/researches/groups/group-004646-afe0061f8e4d_research.md`

## `sources/bpf-next/tools/testing/selftests/net/in_netns.sh`
- Purpose: tiny helper to run an arbitrary command inside a fresh network namespace with loopback enabled.
- Important symbols/configuration:
  - Namespace name: `NETNS="ns-$(mktemp -u XXXXXX)"`.
  - `setup()` creates namespace and brings `lo` up.
  - `cleanup()` deletes namespace; installed via `trap cleanup EXIT`.
- Dependencies/integration:
  - Depends on `ip netns`.
  - Used by wrapper scripts to isolate sysctl state or per-test kernel namespace state.
- Risks/notes:
  - Uses `mktemp -u`, so namespace name allocation is not race-safe.
  - Assumes `ip netns del` succeeds on exit; no `|| true` fallback.
  - Good reusable pattern for selftests that only need namespace isolation and no topology.
