# Research: sources/binutils-gdb/gdb/registry.h

Source group: `group-000346-1ca21ca3c47e`
Grouped report: `Docs/researches/groups/group-000346-1ca21ca3c47e_research.md`

## `sources/binutils-gdb/gdb/registry.h`
- Purpose: generic attachment mechanism that lets modules associate typed auxiliary data with container objects without those containers knowing module-specific details.
- Core design:
  - `registry<T>` stores a vector of `void *` fields per object.
  - Static per-registry-type registration table maps key indices to cleanup callbacks.
  - `registry_accessor<T>` defaults to reading `obj->registry_fields`, but can be specialized when storage is elsewhere.
  - Nested `registry<T>::key<DATA,Deleter>` gives type-safe `get`, `set`, `emplace`, `try_emplace`, and `clear`.
- Important behavior:
  - New keys are allocated globally per `T` and permanently extend all `registry<T>` instances’ field vectors by index.
  - `clear_registry` walks all stored fields and invokes registered cleanup callbacks.
- Dependencies:
  - Uses templates, `std::vector`, `std::default_delete`, `std::enable_if`, and move/forwarding utilities.
- Integration role: foundational infrastructure used in this subset by `regcache_descr_handle` and `reggroups_data` to attach per-`gdbarch` state.
- Risks:
  - `set` overwrites without destroying prior data; callers must use `clear` if replacement ownership matters.
  - Because key registration is global/static per `T`, key creation order affects index layout permanently for the process lifetime.
- Study notes: key to understanding how GDB avoids hard dependencies between modules while still caching per-object state.
