# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/verify_pkcs7_sig.c

Source group: `group-004590-e88cb5a2d521`
Grouped report: `Docs/researches/groups/group-004590-e88cb5a2d521_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/verify_pkcs7_sig.c`
- Purpose: end-to-end tests for PKCS#7 signature verification kfunc usage from BPF, covering map-fed data/signatures and fsverity+xattr enforcement.
- Important symbols/config: `struct data` is the map ABI; `libbpf_print_cb()` detects missing `bpf_verify_pkcs7_signature` support; helper routines shell out to `verify_sig_setup.sh` and `sign-file`, parse module signatures, and manipulate keyrings/xattrs.
- Dependencies/integration: depends on two skeletons (`test_verify_pkcs7_sig`, `test_sig_in_xattr`), Linux keyring syscalls, fsverity support, module signature format (`struct module_signature`), and external helper binaries/scripts in the selftests tree.
- Risks/study notes: environment-sensitive and feature-gated; many branches intentionally tolerate unavailable modules or fsverity support by skipping; correctness hinges on BSS-controlled keyring IDs, signature sizes, and monitored PID filtering.
