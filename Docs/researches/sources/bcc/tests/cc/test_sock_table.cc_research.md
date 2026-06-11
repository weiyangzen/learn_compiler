# Research: sources/bcc/tests/cc/test_sock_table.cc

Source group: `group-000077-2e209b531abb`
Grouped report: `Docs/researches/groups/group-000077-2e209b531abb_research.md`

## `sources/bcc/tests/cc/test_sock_table.cc`
- Purpose: covers `BPF_SOCKMAP` and `BPF_SOCKHASH` declarations and minimal userspace update/remove semantics.
- Important symbols/config: expected update result depends on kernel version (`<5.15` vs `>=5.15`) because pre-5.15 kernels required established TCP sockets for updates; tests use UDP sockets intentionally.
- Dependencies: kernel `>=4.18`, socket APIs, `BPF.h`, Catch2.
- Integration role: verifies map declarations, helper method availability in inline BPF (`sock_map_update`, `sock_hash_update`, redirect helpers), and host-side update behavior against kernel rules.
- Risks/study notes: behavior is kernel-version-specific and protocol-specific; success/failure here is not purely library-driven.
