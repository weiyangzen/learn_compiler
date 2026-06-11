# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/tc_links.c

Source group: `group-004587-11f473f662c2`
Grouped report: `Docs/researches/groups/group-004587-11f473f662c2_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/tc_links.c`
- Purpose: broad coverage of TCX link-based attachment semantics: basic attach, ordered insertion, revision checks, replace/update, invalid option handling, coexistence with classic TC, device deletion cleanup, ingress qdisc cases, and mixed classic/TCX chains.
- Important symbols/config: `bpf_program__attach_tcx()`, `bpf_link__update_program()`, `bpf_link__detach()`, `bpf_prog_query_opts()`, `LIBBPF_OPTS_RESET(optl, ...)`; `ping_cmd` drives actual packet traversal; many helpers parameterize on `BPF_TCX_INGRESS` or `BPF_TCX_EGRESS`.
- Dependencies: `test_tc_link.skel.h` supplies multiple `tc1..tc7` programs and BSS `seen_tc*`; `netlink_helpers.h` builds raw qdisc replace requests; `tc_helpers.h` supplies count/reset utilities; shell `ip`, `tc`, and `ping` are invoked directly.
- Integration role: this is the main user-space spec for the newer TCX link ABI. It validates ordering by both query metadata (`prog_ids`, `link_ids`, `revision`) and real packet execution (`seen_tc*`).
- Risks: very environment-heavy; relies on root/network namespace privileges, working `ip`/`tc`, loopback ifindex `1`, and exact errno/revision behavior. Some cleanup paths intentionally assert transient counts during teardown.
- Study notes: key concepts are relative insertion flags (`BPF_F_BEFORE`, `BPF_F_AFTER`, `BPF_F_LINK`, `BPF_F_ID`), optimistic concurrency via `expected_revision`, and separation between classic TC filter chains and TCX-managed chains.
