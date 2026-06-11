# Research: sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/vxlan_fdb_veto.sh

Source group: `group-004613-a76ee3ec7a86`
Grouped report: `Docs/researches/groups/group-004613-a76ee3ec7a86_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/vxlan_fdb_veto.sh`
- Purpose: verifies mlxsw veto paths for VXLAN FDB operations that cannot be offloaded, including create/replace/append/changelink rollback scenarios.
- Important symbols/config: `LOCAL_IP`, `REMOTE_IP_1/2`, `UDPCSUM_FLAFS`, `MC_IP`, `ALL_TESTS`; one bridge plus one VXLAN device is prepared once for all tests.
- Integration role: uses `bridge fdb` and `ip link set ... type vxlan` error paths and checks for driver extack text containing `mlxsw_spectrum`.
- Dependencies: `lib.sh`, `ip`, `bridge`, `grep`; requires stderr content from kernel/userspace plumbing to preserve extack strings.
- Risks: extack string match is driver-name specific; failures can come from userspace formatting changes rather than kernel behavior; setup uses fixed names (`br0`, `vxlan0`).
- Study notes: good minimal reference for how selftests distinguish “command failed” from “failed with the expected driver veto reason”.
