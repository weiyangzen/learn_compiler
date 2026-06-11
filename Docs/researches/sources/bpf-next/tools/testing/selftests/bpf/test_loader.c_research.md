# Research: sources/bpf-next/tools/testing/selftests/bpf/test_loader.c

Source group: `group-004603-0a7561217914`
Grouped report: `Docs/researches/groups/group-004603-0a7561217914_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/test_loader.c`
- **Purpose:** Generic metadata-driven loader/executor for verifier-style selftests encoded through BTF decl tags on BPF programs.
- **Key symbols/config:** Core structs `test_spec`, `test_subspec`, `expected_msgs`; parsing pipeline `parse_test_spec()` over decl tags; execution flow `run_subtest()`/`process_subtest()`; message/regex validation helpers; optional BTF fixup for anonymous-parameter `__naked` funcs.
- **Dependencies/integration/risk notes:** Integrates libbpf object loading, capability dropping/restoring, program info/disassembly streams, `bpf_prog_test_run_opts`, struct_ops attachment, and custom BTF. Key study point is how declarative test annotations (`test_expect_*`, `test_prog_flags`, `test_arch`, `load_mode`, etc.) drive load/execute/assert behavior. Risks are format sensitivity, high complexity, and implicit coupling to `bpf_misc.h`, BTF tags, and libbpf stream APIs.
