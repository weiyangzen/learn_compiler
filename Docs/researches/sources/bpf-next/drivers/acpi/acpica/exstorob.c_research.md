# Research: sources/bpf-next/drivers/acpi/acpica/exstorob.c

Source group: `group-001024-cc18feaa9766`
Grouped report: `Docs/researches/groups/group-001024-cc18feaa9766_research.md`

## `sources/bpf-next/drivers/acpi/acpica/exstorob.c`
- Purpose: concrete copy helpers for buffer-to-buffer and string-to-string stores.
- Important symbols/config: buffer stores honor `AOPOBJ_STATIC_POINTER`, zero-fill the destination before copy when it fits, and preserve source buffer flags; string stores may reuse existing mutable storage or allocate a new NUL-terminated buffer.
- Dependencies/integration: these helpers are called only after type compatibility/conversion is established by higher-level store code.
- Risks/study notes: buffer truncation is logged but accepted; string reuse only happens when `length < target_length`, not `<=`, so equal-length copies reallocate if the target is mutable. Static pointers are treated as table-backed memory and never freed in place.
