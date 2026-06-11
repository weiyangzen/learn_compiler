# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_verify_pkcs7_sig.c

Source group: `group-004597-61bb9661a85a`
Grouped report: `Docs/researches/groups/group-004597-61bb9661a85a_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_verify_pkcs7_sig.c`
- Purpose/integration: sleepable LSM test for key lookup and PKCS#7 signature verification over user-provided data/signature blobs.
- Key symbols/deps/risks: large array map `data_input` with `struct data`, globals `monitored_pid`, `user_keyring_serial`, `system_keyring_id`, and `BPF_PROG(bpf, ...)`. The program copies a user pointer out of `attr->value`, bounds-checks lengths, builds dynptrs, looks up either a user or system keyring, and calls `bpf_verify_pkcs7_signature()`. Memory footprint is large, and control flow intentionally remaps unexpected errors with `set_if_not_errno_or_zero()`.
