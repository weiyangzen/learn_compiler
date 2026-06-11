# Research: sources/bpf-next/drivers/comedi/drivers/ni_routing/ni_device_routes.c

Source group: `group-001208-4dbfac92d83a`
Grouped report: `Docs/researches/groups/group-001208-4dbfac92d83a_research.md`

## `sources/bpf-next/drivers/comedi/drivers/ni_routing/ni_device_routes.c`
Provides the runtime registry of generated per-board route tables via `ni_device_routes_list[]`, terminated by `NULL`. This is the visible board-selection table that higher-level assignment code will scan.

Dependencies are `ni_device_routes.h` and `ni_device_routes/all.h`, which supply the struct definition and the per-board externs. Integration role is simple but central: if a board is not listed here, assignment code cannot discover its route table even if a declaration exists elsewhere. Risk: this file’s list is smaller than the declarations in `all.h` (`ni_pxie_6535_device_routes`, `ni_pxie_6738_device_routes` are declared there but not listed here), which suggests generator drift or an intentionally incomplete subset. Study note: the table contains pointers, not copies, so the lifetime and immutability of the generated `struct ni_device_routes` objects matter.
