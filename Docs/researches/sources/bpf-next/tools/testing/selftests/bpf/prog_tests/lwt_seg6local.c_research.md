# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/lwt_seg6local.c

Source group: `group-004583-bba6b4df3746`
Grouped report: `Docs/researches/groups/group-004583-bba6b4df3746_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/lwt_seg6local.c`
- Purpose: constructs a six-namespace SRv6 path to validate `seg6local End.BPF` actions chained with standard SR behaviors.
- Important symbols/config: `setup()` creates veth chain, addresses, routes, SRv6 endpoints (`encap_srh`, `add_egr_x`, `pop_egr`, `inspect_t`), and forwarding sysctls; `test_lwt_seg6local()` sends a UDP payload `"foobar"` from NS1 to NS6 and asserts receipt.
- Dependencies/integration: uses raw object `test_lwt_seg6local.bpf.o`, namespace helpers, and socket helpers.
- Risks/study notes: topology/setup comments are crucial; this is a high-value integration test for SRH manipulation order and endpoint chaining, but host-side only observes end-to-end delivery.
