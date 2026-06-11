# Research: sources/bpf-next/tools/testing/selftests/bpf/test_kmods/bpf_testmod_kfunc.h

Source group: `group-004603-0a7561217914`
Grouped report: `Docs/researches/groups/group-004603-0a7561217914_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/test_kmods/bpf_testmod_kfunc.h`
- **Purpose:** Shared declarations and supporting structs for `bpf_testmod` kfunc-based tests, usable from both kernel and BPF sides.
- **Key symbols/config:** Argument structs (`prog_test_pass*`, `fail*`, socket args, `bpf_testmod_ctx`), `__ksym` declarations for many test kfuncs, `#ifndef __KERNEL__` handling for users of generated `vmlinux.h`.
- **Dependencies/integration/risk notes:** Important ABI boundary: types and parameter annotations like `mem__sz`, `it__iter`, `str__str`, nullable/trusted/ref semantics are what verifier/BTF tests exercise.
