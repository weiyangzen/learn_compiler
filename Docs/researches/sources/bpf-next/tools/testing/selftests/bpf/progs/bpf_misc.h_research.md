# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/bpf_misc.h

Source group: `group-004591-3e18fb07c721`
Grouped report: `Docs/researches/groups/group-004591-3e18fb07c721_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/bpf_misc.h`
Large shared test-annotation header defining BTF decl tags for expectations (`__success`, `__failure`, `__msg`, `__retval`, arch gating, load mode, stdout/stderr matching, etc.), plus misc utility macros and arch-specific `SYS_PREFIX`. This is core test-loader metadata infrastructure rather than runtime code; many fixtures rely on it to express verifier/JIT expectations.
