# Research: sources/bpf-next/tools/testing/selftests/net/vrf-xfrm-tests.sh

Source group: `group-004657-68843fe0cda8`
Grouped report: `Docs/researches/groups/group-004657-68843fe0cda8_research.md`

## `sources/bpf-next/tools/testing/selftests/net/vrf-xfrm-tests.sh`
- Purpose: tests combinations of VRF, XFRM policies/states, XFRM devices, and optional qdisc on the VRF device.
- Important symbols/config: topology helpers `create_vrf`, `create_ns`, `connect_ns`; `setup_xfrm`, `setup_xfrm_dev`, `run_tests`; hardcoded ESP auth/encryption keys and SPIs.
- Dependencies/integration: `lib.sh`, `ip xfrm`, `ping`/`ping6`, `tc`, VRF and XFRM kernel support.
- Risks/study notes: known failing selector cases are commented out rather than marked expected-fail; result counters rely on shell arithmetic with initially empty vars.
