# Research: sources/bpf-next/tools/testing/selftests/size/get_size.c

Source group: `group-004667-dc6403455824`
Grouped report: `Docs/researches/groups/group-004667-dc6403455824_research.md`

## `sources/bpf-next/tools/testing/selftests/size/get_size.c`
Purpose: tiny freestanding selftest that prints runtime RAM usage with minimal self-perturbation using only raw syscalls. Important symbols: `print()`, `num_to_str()`, `print_k_value()`, and `_start()` instead of `main()`. Dependencies/integration: uses only `SYS_sysinfo`, `SYS_write`, and `SYS_exit`; output is TAP-ish text rather than kselftest helper macros. Risks: without startup files and TLS init, any libc behavior beyond direct `syscall()` is unsafe; comments explicitly warn about `errno`/TLS assumptions. Study notes: this is a binary-size-conscious diagnostic, not a typical selftest executable.
