# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_verif_scale2.c

Source group: `group-004597-61bb9661a85a`
Grouped report: `Docs/researches/groups/group-004597-61bb9661a85a_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_verif_scale2.c`
- Purpose/integration: same large verifier-scale pattern as scale1, but with `ATTR __always_inline` and `vmlinux.h` include to change inlining/codegen.
- Key symbols/deps/risks: still 90 `jhash()` calls over 14-byte windows; useful for comparing verifier cost across inlined versus non-inlined helper code.
