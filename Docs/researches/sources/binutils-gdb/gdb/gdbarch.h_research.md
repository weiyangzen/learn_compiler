# Research: sources/binutils-gdb/gdb/gdbarch.h

Source group: `group-000310-d94365cf43cc`
Grouped report: `Docs/researches/groups/group-000310-d94365cf43cc_research.md`

## `sources/binutils-gdb/gdb/gdbarch.h`
- Purpose: primary hand-written header for GDB’s dynamic architecture subsystem. It defines the lifecycle, registration model, typed tdep storage, enums, helper APIs, and then pulls in the generated hook declarations.
- Important symbols/configuration:
  - `gdbarch_tdep_base` / `gdbarch_tdep_up`: RTTI-enabled base for architecture-private data.
  - `gdbarch_tdep<T>`: typed accessor using `gdb::checked_static_cast`.
  - `gdbarch_info`: architecture selection inputs (`bfd_arch_info`, endianness, `abfd`, `osabi`, target description).
  - Registration/lifecycle: `gdbarch_register`, `gdbarch_alloc`, `gdbarch_free`, `gdbarch_update_p`, `gdbarch_find_by_info`.
  - Helpers: `gdbarch_num_cooked_regs`, `gdbarch_stack_grows_down`.
  - Enums: `function_call_return_method`, `memtag_type`, `call_dummy_location_type`.
- Dependencies: broad cross-cut across GDB core: frames, disassembly, inferior run control, solib handling, registry, memory-region APIs, and `regcache`.
- Integration role: central contract between per-architecture `*-tdep.c` code and the generic debugger core. It owns architecture object creation, typed backend-private state, and generated hook exposure.
- Risks: high coupling; inline helpers encode assumptions, e.g. stack growth derives solely from `gdbarch_inner_than`; because the public hook surface is generated, stale generated files or misunderstood metadata can mislead readers.
- Study notes: read this before the generated header. Follow the path `gdbarch_register`/`gdbarch_alloc` plus `set_gdbarch_*` calls to understand how backends populate the object.
