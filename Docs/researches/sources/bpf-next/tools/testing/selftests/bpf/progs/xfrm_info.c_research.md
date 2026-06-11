# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/xfrm_info.c

Source group: `group-004603-0a7561217914`
Grouped report: `Docs/researches/groups/group-004603-0a7561217914_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/xfrm_info.c`
- **Purpose:** Tiny TC selftest program pair for skb XFRM metadata set/get helpers.
- **Key symbols/config:** Global test state via `req_if_id` and `resp_if_id`; local preserved-layout mirror `bpf_xfrm_info___local`; entrypoints `set_xfrm_info()` and `get_xfrm_info()`.
- **Dependencies/integration/risk notes:** Relies on `__ksym` kfunc-style helpers `bpf_skb_set_xfrm_info` and `bpf_skb_get_xfrm_info`. Integration role is test-only state transfer validation through global data sections; no packet parsing.
