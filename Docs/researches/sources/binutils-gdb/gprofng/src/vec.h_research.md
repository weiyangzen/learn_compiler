# Research: sources/binutils-gdb/gprofng/src/vec.h

Source group: `group-000476-b85bd1f9610c`
Grouped report: `Docs/researches/groups/group-000476-b85bd1f9610c_research.md`

## `sources/binutils-gdb/gprofng/src/vec.h`
- Purpose: homegrown templated dynamic vector with runtime type tagging used pervasively across gprofng and its IPC layer.
- Important symbols/config: `Vector<T>` methods (`append`, `insert`, `remove`, `sort`, `bisearch`, `destroy`), `VecType` enum, specialized `type()` declarations, `Destroy`/`VecSize`/`Vec_loop` macros, custom templated `qsort`.
- Dependencies: `libiberty.h`, C runtime allocation/string APIs.
- Integration role: foundational container for nearly every IPC payload and many core model collections. Its `type()` specializations are what let `ipcio.cc` serialize nested vectors generically.
- Risks: bounds are largely asserted rather than hardened; `remove()` leaves the removed item copied into the vacated tail slot, which is only “good when ITEM is a pointer type”; ownership semantics differ between generic `destroy()` and `Vector<char*>::destroy()`; manual memory management and raw `memmove`/`xrealloc` dominate.
- Study notes: if a new `Vector<...>` element type is introduced and ever crosses IPC boundaries, both `type()` specialization and `sendAVal()/readAVal()` support must be added.
