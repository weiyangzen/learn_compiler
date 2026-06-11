# Research: sources/bpf-next/tools/testing/selftests/bpf/verifier/ctx_sk_lookup.c

Source group: `group-004605-04f10a85e816`
Grouped report: `Docs/researches/groups/group-004605-04f10a85e816_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/verifier/ctx_sk_lookup.c`
- Purpose: context-access matrix for `struct bpf_sk_lookup`.
- Important symbols/config: first case exhaustively validates legal 1/2/4-byte reads across scalar fields, 1/2/4-byte chunking of IPv6 arrays, and 8-byte read of `sk`; later cases reject illegal widths, out-of-bounds reads, unaligned accesses, and all writes.
- Dependencies/integration: requires `.prog_type = BPF_PROG_TYPE_SK_LOOKUP` and `.expected_attach_type = BPF_SK_LOOKUP`.
- Risks/study notes: this file is effectively a whitelist/blacklist specification for verifier context access rules on SK_LOOKUP programs.
