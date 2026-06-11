# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_lwt.c

Source group: `group-004600-03f7ba09ea27`
Grouped report: `Docs/researches/groups/group-004600-03f7ba09ea27_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_lwt.c`
Validates direct packet access permissions and context-field access rules for LWT program types. Key symbols are the `lwt_in`, `lwt_out`, and `lwt_xmit` entrypoints, plus `bpf_skb_change_head()` and `tc_classid` access tests. Integration role is program-type-specific verifier policy coverage; study notes are that packet reads are broadly allowed, packet writes are only allowed for `lwt_xmit`, and `tc_classid` is rejected across these contexts.
