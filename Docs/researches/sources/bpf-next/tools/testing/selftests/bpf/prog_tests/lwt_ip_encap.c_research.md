# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/lwt_ip_encap.c

Source group: `group-004583-bba6b4df3746`
Grouped report: `Docs/researches/groups/group-004583-bba6b4df3746_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/lwt_ip_encap.c`
- Purpose: end-to-end namespace topology test for LWT IP/GRE encapsulation on ingress and egress, with IPv4/IPv6 and optional VRF variants.
- Important symbols/config: builds three namespaces and two parallel routes (“top” direct and “bottom” GRE path), installs LWT routes using sections `encap_gre`/`encap_gre6`, validates ping success/failure transitions, and includes `test_gso_fix()` for large TCP payload handling.
- Dependencies/integration: heavy use of `SYS()` shelling to `ip`, namespace helpers, `network_helpers`, and raw object `test_lwt_ip_encap.bpf.o`.
- Risks/study notes: topology construction is intricate and stateful; comments are essential because most semantics live in route programming. Good reference for how LWT tests encode routing scenarios without skeleton-based attachment.
