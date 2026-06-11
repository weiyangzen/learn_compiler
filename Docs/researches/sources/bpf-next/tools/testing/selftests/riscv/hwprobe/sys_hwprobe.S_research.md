# Research: sources/bpf-next/tools/testing/selftests/riscv/hwprobe/sys_hwprobe.S

Source group: `group-004664-696fda081530`
Grouped report: `Docs/researches/groups/group-004664-696fda081530_research.md`

## `sources/bpf-next/tools/testing/selftests/riscv/hwprobe/sys_hwprobe.S`
Purpose: raw syscall shim for `riscv_hwprobe`.

Important symbols/configuration: hardcodes syscall number `258`, loads it into `a7`, performs `ecall`, and returns the kernel result unchanged.

Dependencies/integration: linked into multiple hwprobe and vector tests.

Risks: syscall number is ABI-sensitive; if it changes, all linked tests fail uniformly. No errno translation is performed, so callers must inspect raw negative returns.

Study notes: intentionally tiny to avoid libc dependency on new interfaces.
