# Research: sources/bcc/tests/python/test_brb2.c

Source group: `group-000077-2e209b531abb`
Grouped report: `Docs/researches/groups/group-000077-2e209b531abb_research.md`

## `sources/bcc/tests/python/test_brb2.c`
- Purpose: simpler PEM-only forwarding eBPF program for a topology that uses Linux bridges instead of BPF bridge logic.
- Important symbols/config: `BPF_HASH(pem_dest, u32, u32, 256)`, `BPF_ARRAY(pem_stats, u32, 1)`, entry `pem` uses `ingress_ifindex` and `bpf_clone_redirect`.
- Dependencies: `bcc/proto.h`.
- Integration role: paired with `test_brb2.py` to isolate PEM forwarding while delegating bridging to the kernel.
- Risks/study notes: packet accounting only covers IPv4/ARP; other ethertypes are ignored.
