# Research: sources/bcc/src/lua/bpf/spec/helper.lua

Source group: `group-000075-33d2ba93b1b4`
Grouped report: `Docs/researches/groups/group-000075-33d2ba93b1b4_research.md`

## `sources/bcc/src/lua/bpf/spec/helper.lua`
Purpose: test bootstrap/shim file that defines FFI `struct bpf_insn` and injects a mock `syscall` module into `package.loaded`.

Important symbols/configuration: mocked `syscall` exposes `bpf`, minimal `c.BPF_MAP`/`c.BPF_PROG`, and `abi.arch = 'x64'`. Mocked `syscall.helpers.strflag` returns a lookup/callable flag table compatible with the production code.

Dependencies/integration: intended to be loaded before specs so compiler modules can require `syscall` without a real ljsyscall/BPF syscall backend.

Risks: only mocks the subset needed by tests; production-only code paths may remain untested. Architecture is fixed to x64 for tests.

Study notes: this file explains why spec files can run in environments without kernel BPF support.
