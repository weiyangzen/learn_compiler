# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/cgrp_kfunc_failure.c

Source group: `group-004591-3e18fb07c721`
Grouped report: `Docs/researches/groups/group-004591-3e18fb07c721_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/cgrp_kfunc_failure.c`
Collection of annotated negative tests for cgroup kfuncs: untrusted/null/frame-pointer/trusted-walked acquire, unreleased refs, illegal release of untrusted or unacquired pointers, and RCU misuse. The `__failure`/`__msg` tags are the critical configuration here; runtime logic exists only to trigger verifier diagnostics.
