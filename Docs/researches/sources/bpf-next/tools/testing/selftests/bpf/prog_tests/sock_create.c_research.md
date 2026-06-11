# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/sock_create.c

Source group: `group-004585-dc1c0ba38155`
Grouped report: `Docs/researches/groups/group-004585-dc1c0ba38155_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/sock_create.c`
- Purpose: tests `BPF_CGROUP_INET_SOCK_CREATE` programs built from raw instruction arrays rather than ELF objects.
- Important symbols/configuration: `tests[]` embeds tiny BPF programs that set `priority`, `mark`, `bound_dev_if`, deny selected socket creations, or rely on compat mode without `expected_attach_type`; `load_prog()` counts instructions until `EXIT`.
- Dependencies: raw `struct bpf_insn` encoding macros from `<linux/bpf.h>`, libbpf `bpf_prog_load`, cgroup attachment, socket creation, and `getsockopt` verification.
- Integration role: low-level verifier/runtime coverage for cgroup sock-create hooks without skeleton generation.
- Risks: hard-coded raw instruction sequences are brittle and harder to maintain; one test labeled “AF_INET6” denial actually sets `.domain = AF_INET`, so intent and parameters should be checked carefully when studying failures.
- Study notes: this file is useful for understanding writable `struct bpf_sock` fields during socket creation and how attach type expectations are enforced at load time.
