# Research: sources/bpf-next/tools/testing/selftests/net/test_vxlan_nolocalbypass.sh

Source group: `group-004656-35053edc130c`
Grouped report: `Docs/researches/groups/group-004656-35053edc130c_research.md`

## `sources/bpf-next/tools/testing/selftests/net/test_vxlan_nolocalbypass.sh`
Purpose: checks VXLAN `[no]localbypass` behavior when the remote VTEP is local.

Important symbols/config:
- `setup()` creates one namespace with `vx0` (`nolarning`, local `198.51.100.1`) and `vx1` on a different UDP port.
- `nolocalbypass()` installs an FDB entry on `vx0` targeting `192.0.2.1:4790`, sets `tc` ingress filters on `vx1` and on `lo`, and toggles `localbypass`/`nolocalbypass` via `ip link set dev vx0 type vxlan ...`.
- JSON link dumps via `jq` verify the `localbypass` flag state.

Dependencies:
- `lib.sh` for namespace setup/cleanup and `ksft_skip`.
- Tools: `ip`, `bridge`, `mausezahn`, `jq`, `tc`.

Integration role:
- Verifies whether encapsulated packets short-circuit into a local VXLAN device or traverse the underlay/loopback path.

Risks:
- Counter-based assertions depend on short sleeps and exact packet counts.
- Like other shell tests here, `run_cmd()` uses `eval`.

Study notes:
- The negative case is encoded by dropping UDP/4790 on `lo`: with `nolocalbypass`, packets should hit that path and never reach `vx1`.
