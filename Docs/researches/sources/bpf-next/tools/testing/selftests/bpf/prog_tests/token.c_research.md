# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/token.c

Source group: `group-004589-eaeae8768df5`
Grouped report: `Docs/researches/groups/group-004589-eaeae8768df5_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/token.c`
- Purpose: large integration test for BPF token delegation through bpffs, especially from user namespaces, covering command/map/prog/BTF permissions, object loading, freplace, implicit token discovery, token info, and kallsyms visibility.
- Important symbols: namespace/mount helpers (`create_and_enter_userns()`, `create_bpffs_fd()`, `materialize_bpffs_fd()`), FD passing (`sendfd()`, `recvfd()`), process split (`child()`, `parent()`, `subtest_userns()`), and many subtests like `userns_map_create()`, `userns_prog_load()`, `userns_obj_priv_prog()`, `userns_obj_priv_implicit_token()`, `userns_bpf_token_info()`.
- Dependencies: raw mount/fs syscalls (`fsopen`, `fsconfig`, `fsmount`, `move_mount`), capability helpers, sysctl helpers, libbpf object APIs, several skeletons (`priv_map`, `priv_prog`, `dummy_st_ops_success`, `token_kallsyms`, `token_lsm`, `priv_freplace_prog`).
- Integration role: end-to-end coverage of delegated BPF authority and libbpf token plumbing, including explicit token FDs, token paths, auto-discovery through `/sys/fs/bpf`, and LSM-mediated denial cases.
- Risks: highly environment-sensitive. It depends on user namespaces, mount namespaces, bpffs support, sysctl mutability, capabilities, and potentially kallsyms visibility. Cleanup/order bugs would be easy because of many FDs, env vars, and child processes.
- Study notes: first understand the child/parent handshake around bpffs delegation. Most subtests then reuse that scaffold to assert specific permission combinations.
