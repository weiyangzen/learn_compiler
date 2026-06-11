# Research: sources/bpf-next/tools/testing/selftests/kexec/test_kexec_jump.c

Source group: `group-004621-0eb36ac0bd3b`
Grouped report: `Docs/researches/groups/group-004621-0eb36ac0bd3b_research.md`

## `sources/bpf-next/tools/testing/selftests/kexec/test_kexec_jump.c`
- Purpose: minimal userspace program to load a tiny in-memory “purgatory” payload with `KEXEC_PRESERVE_CONTEXT` and issue two `RB_KEXEC` reboots to validate kexec jump/return behavior.
- Important symbols: inline assembly labels `purgatory_start`, `purgatory_start_b`, `purgatory_end`; `struct kexec_segment segment`; syscalls `__NR_kexec_load`, `__NR_reboot`.
- Dependencies/config: x86_64 inline assembly, `linux/kexec.h`, `linux/reboot.h`.
- Integration role: executable used by `test_kexec_jump.sh` to check that the kernel can jump into and back from a preserved-context image.
- Risks: architecture-specific and extremely low-level; relies on debug exception handling via `int3`. No SPDX comment on the C file body header beyond the script set.
- Study notes: the payload alternates return addresses between two stubs by rewriting the stack slot at `8(%rsp)`.
