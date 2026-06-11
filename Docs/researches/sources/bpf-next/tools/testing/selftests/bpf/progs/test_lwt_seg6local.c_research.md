# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_lwt_seg6local.c

Source group: `group-004596-53895209969d`
Grouped report: `Docs/researches/groups/group-004596-53895209969d_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_lwt_seg6local.c`
Comprehensive Segment Routing v6 local-processing selftest with SRH parsing, TLV insertion/removal, padding maintenance, and `SEG6_LOCAL_ACTION_END_X`/`END_T` actions. Important symbols are the packed SRH/TLV structs, `get_srh()`, `is_valid_tlv_boundary()`, `add_tlv()`, `delete_tlv()`, and the staged entry programs `__encap_srh`, `__add_egr_x`, `__pop_egr`, `__inspect_t`. It integrates as a high-value stress test for SRv6 helpers and verifier loops; study the careful bounds math and padding logic.
