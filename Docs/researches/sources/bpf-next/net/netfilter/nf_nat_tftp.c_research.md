# Research: sources/bpf-next/net/netfilter/nf_nat_tftp.c

Source group: `group-004111-753dc8b0a530`
Grouped report: `Docs/researches/groups/group-004111-753dc8b0a530_research.md`

## `sources/bpf-next/net/netfilter/nf_nat_tftp.c`
Purpose: Minimal NAT helper for TFTP. It does not rewrite payloads; it installs a conntrack expectation for the upcoming server reply/data channel so NAT follows the master flow.

Important symbols/configuration:
- `nat_helper_tftp`: NAT helper registration object.
- `help()`: fills `exp->saved_proto.udp.port` from the master’s original source port, sets `exp->dir = IP_CT_DIR_REPLY`, assigns `exp->expectfn = nf_nat_follow_master`, and registers the expectation.
- `nf_nat_tftp_hook`: global hook pointer set through RCU in init/fini.

Dependencies:
- Conntrack expectation APIs: `nf_ct_expect_related`, `nf_ct_helper_log`.
- TFTP conntrack declarations from `nf_conntrack_tftp.h`.
- Generic NAT follow-master callback `nf_nat_follow_master`.

Integration role:
- Serves as the NAT-side companion to TFTP conntrack helper logic via `nf_nat_tftp_hook`.
- Module lifecycle is just register helper + publish hook, then clear hook + unregister on exit.

Risks:
- Very narrow behavior: if expectation install fails, packet is dropped immediately.
- Assumes the master tuple/source port is the correct basis for related-flow NAT following; there is no protocol payload validation here.

Study notes:
- This file is a good contrast with SIP: TFTP NAT handling is expectation-only, with no packet text mangling.
- `BUG_ON(nf_nat_tftp_hook != NULL)` shows the design assumption of a single active backend.
