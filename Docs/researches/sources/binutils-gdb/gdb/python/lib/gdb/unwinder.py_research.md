# Research: sources/binutils-gdb/gdb/python/lib/gdb/unwinder.py

Source group: `group-000340-0c649aa5a24e`
Grouped report: `Docs/researches/groups/group-000340-0c649aa5a24e_research.md`

## `sources/binutils-gdb/gdb/python/lib/gdb/unwinder.py`
- Purpose: Python-side base API for custom unwinders and their registration.
- Important symbols/config: `Unwinder` validates string `name`, exposes boolean `enabled` whose setter invalidates cached frames, and requires `__call__(pending_frame)`; `FrameId` is the Python representation used when constructing unwind info; `register_unwinder` prepends into `frame_unwinders` with optional replace.
- Dependencies/integration/risks: accepts global, `gdb.Objfile`, or `gdb.Progspace` loci; name uniqueness is per locus, and cache invalidation happens on both enable toggles and registrations.
