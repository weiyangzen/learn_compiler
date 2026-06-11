# Research: sources/binutils-gdb/bfd/ptrace-core.c

Source group: `group-000146-9b659a0250ae`
Grouped report: `Docs/researches/groups/group-000146-9b659a0250ae_research.md`

## `sources/binutils-gdb/bfd/ptrace-core.c`

- Purpose: BFD core-file backend for systems whose crash dumps begin with a `struct ptrace_user` image and identify themselves with `_BCS_PTRACE_MAGIC` / `_BCS_PTRACE_REV`.
- Important symbols/configuration: `trad_core_struct` stores `.data`, `.stack`, `.reg` sections plus the raw `ptrace_user`; macros `core_upage`, `core_datasec`, `core_stacksec`, `core_regsec`; main probe `ptrace_unix_core_file_p`; accessors `ptrace_unix_core_file_failing_command` and `ptrace_unix_core_file_failing_signal`; target descriptor `core_ptrace_vec`. The whole file is gated by `PTRACE_CORE`.
- Dependencies: system headers for `ptrace_user`, signal handling, stack constants like `USRSTACK`, and generic core-file helpers. Byte-swap operations are deliberately unimplemented and routed to `abort()` via `swap_abort`.
- Integration role: when enabled, this backend maps a native ptrace-based core dump into three BFD sections and exposes failing command/signal metadata for debugger/core consumers. It plugs into the BFD core-file jump tables but does not support writing, linking, symbols, or endianness conversion.
- Risks: highly platform-specific and trusts fields from the on-disk `ptrace_user` for section sizes, addresses, and file offsets. There is essentially no bounds validation beyond the initial structure read. Any path that tries generic byte-swapping aborts immediately. The target name is `"trad-core"`, so distinguishing it from other traditional core backends requires following compile-time registration rather than just the string.
- Study notes: focus on the section synthesis from `u.pt_*` fields and the deliberate minimalism: this backend is a thin adapter around a native kernel/user-struct layout, not a portable core format parser.
