# Research: sources/bpf-next/tools/testing/selftests/drivers/net/napi_id.py

Source group: `group-004613-a76ee3ec7a86`
Grouped report: `Docs/researches/groups/group-004613-a76ee3ec7a86_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/napi_id.py`
- Purpose: Python harness that validates `SO_INCOMING_NAPI_ID` support through a helper server.
- Important symbols/config: `NetDrvEpEnv` provides endpoint addresses and remote namespace; `rand_port()`, `bkg()`, and `cmd()` orchestrate the helper and client traffic.
- Integration role: starts `napi_id_helper`, sends one TCP byte from the remote endpoint with `socat`, and expects helper exit code 0.
- Dependencies: `lib.py` test framework, `socat`, compiled `napi_id_helper` binary in `cfg.test_dir`.
- Risks: almost all validation is delegated to the helper; if helper startup races or `socat` is unavailable remotely, the test fails for infrastructure reasons.
- Study notes: very thin control plane; most kernel-facing logic is in the C helper.
