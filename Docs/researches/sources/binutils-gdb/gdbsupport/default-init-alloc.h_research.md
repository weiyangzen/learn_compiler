# Research: sources/binutils-gdb/gdbsupport/default-init-alloc.h

Source group: `group-000414-e328016504ee`
Grouped report: `Docs/researches/groups/group-000414-e328016504ee_research.md`

## `sources/binutils-gdb/gdbsupport/default-init-alloc.h`
Allocator adapter that overrides default construction to use default-initialization (`::new(ptr) U`) instead of value-initialization, defaulting to `std::pmr::polymorphic_allocator` when available or `std::allocator` otherwise. Key pieces are `default_init_allocator`, its `rebind`, and `construct(U *ptr)`; the main risk is accidental use with code that assumes zeroed trivial elements.
