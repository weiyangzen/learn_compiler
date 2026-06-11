# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/verif_stats.c

Source group: `group-004590-e88cb5a2d521`
Grouped report: `Docs/researches/groups/group-004590-e88cb5a2d521_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/verif_stats.c`
- Purpose: sanity check that verifier statistics are surfaced through `bpf_prog_info.verified_insns`.
- Important symbols/config: loads `trace_vprintk.lskel`, then calls `bpf_prog_get_info_by_fd()` on `skel->progs.sys_enter.prog_fd` and asserts `info.verified_insns > 0`.
- Dependencies/integration: uses the lightweight skeleton form (`.lskel.h`) and libbpf prog-info API only.
- Risks/study notes: minimal harness; failure usually means either load failed or kernel no longer populates verifier stats for loaded programs.
