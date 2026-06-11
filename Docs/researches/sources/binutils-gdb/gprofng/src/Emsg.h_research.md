# Research: sources/binutils-gdb/gprofng/src/Emsg.h

Source group: `group-000467-b6b28dd2377f`
Grouped report: `Docs/researches/groups/group-000467-b6b28dd2377f_research.md`

## `sources/binutils-gdb/gprofng/src/Emsg.h`
- Purpose: declarations for diagnostic message objects, intrusive message queues, and the reusable `DbeMessages` mixin.
- Important symbols/configuration: `Cmsg_warn` classifies messages (`WARN`, `ERROR`, `FATAL`, `COMMENT`, `PARSER`, `ARCHIVE`). `Emsg` stores `warn`, `flavor`, `par`, `text`, and public `next`. `DbeMessages::append_msg()` is annotated with `format(printf, 3, 4)`.
- Dependencies: `Emsgnum.h` for flavor codes and `vec.h` for `Vector<Emsg*>`.
- Integration role: lightweight, reusable plumbing for any subsystem that needs to accumulate human-readable diagnostics.
- Risks: raw ownership everywhere, intrusive `next` pointer exposed to friend queue logic, and `DbeMessages::msgs` is public so callers can bypass encapsulation.
- Study notes: `Emsgqueue` is a linked-list queue, while `DbeMessages` stores messages in a `Vector`; the codebase uses both styles.
