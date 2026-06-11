# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/jit-reader-host.c

Source group: `group-000373-d1ce6c966143`
Grouped report: `Docs/researches/groups/group-000373-d1ce6c966143_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/jit-reader-host.c`
Host-side JIT test that mmaps executable memory, copies two raw machine-code blobs into it, builds a `jithost_abi` symfile description, registers a single `jit_code_entry`, and executes both JIT functions. Dependencies are `JIT_READER_H`, `jit-reader-host.h`, `jit-protocol.h`, `mmap`, and hardcoded AMD64 machine code semantics; integration role is end-to-end testing of a custom JIT reader and unwinder. Risk is architecture specificity and raw executable-memory execution.
