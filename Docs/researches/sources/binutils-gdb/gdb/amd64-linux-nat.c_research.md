# Research: sources/binutils-gdb/gdb/amd64-linux-nat.c

Source group: `group-000277-a31ddcd18806`
Grouped report: `Docs/researches/groups/group-000277-a31ddcd18806_research.md`

## `sources/binutils-gdb/gdb/amd64-linux-nat.c`
- Purpose: GNU/Linux x86-64 native target code for live register access, XSAVE/FXSAVE handling, 32-bit inferior compatibility, TLS register access, thread-local storage lookup for `libthread_db`, and siginfo layout fixups.
- Important symbols/configuration:
  - Target class: `amd64_linux_nat_target` overriding `fetch_registers`, `store_registers`, `low_siginfo_fixup`.
  - 32-bit-on-64-bit support: `amd64_linux_gregset32_reg_offset`; `amd64_linux_collect_native_gregset` sign-extends `EAX` into `RAX` to preserve Linux syscall restart semantics.
  - Core/native reg transfer: `supply_gregset`, `fill_gregset`, `supply_fpregset`, `fill_fpregset`.
  - TLS / thread area: `ps_get_thread_area` handles i386 TLS GDT vs amd64 FS/GS base lookup.
  - Init: populates global `amd64_native_gregset{32,64}_*` tables and registers the Linux nat target.
- Dependencies: Linux ptrace, regset/uio headers, AMD64/i386/x86 Linux tdep and nat helpers, XSAVE support, proc-service API, siginfo conversion helpers.
- Integration role: native Linux inferior child target for amd64; also provides process-service callback used by `libthread_db` and supports mixed 32/64-bit inferiors under one GDB.
- Risks:
  - Mixed-width handling is subtle; the `EAX` sign-extension workaround is there specifically to avoid restarted-syscall breakage when restoring 32-bit inferiors.
  - XSAVE path depends on `have_ptrace_getregset`; kernels with partial or buggy XSAVE copying require defensive zero-initialization.
  - `low_siginfo_fixup` uses current-frame architecture to decide 32-bit/x32/native translation, so wrong frame context would misconvert siginfo.
- Study notes: this file is a good example of GDB’s “amd64 native debugger but possibly i386 inferior” complexity; many branches exist solely for cross-width correctness.
