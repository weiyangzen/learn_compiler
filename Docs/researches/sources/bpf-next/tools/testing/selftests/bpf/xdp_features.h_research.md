# Research: sources/bpf-next/tools/testing/selftests/bpf/xdp_features.h

Source group: `group-004606-337fe5ce5f47`
Grouped report: `Docs/researches/groups/group-004606-337fe5ce5f47_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/xdp_features.h`
Purpose: shared protocol definitions for `xdp_features` control/data-plane coordination. Important symbols are `enum test_commands`, fixed DUT control/echo ports, and `struct tlv_hdr` with big-endian `type/len`. Integration role: ABI contract between tester and DUT processes and likely companion BPF/user-space components. Risks/study notes: small header, but wire format is fixed; byte order must be respected everywhere.
