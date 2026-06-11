# Research: sources/bcc/libbpf-tools/map_helpers.h

Source group: `group-000067-e53338f5d387`
Grouped report: `Docs/researches/groups/group-000067-e53338f5d387_research.md`

## `sources/bcc/libbpf-tools/map_helpers.h`
- **Purpose:** Declares the shared userspace helper `dump_hash()` for libbpf-based tools.
- **Important symbols/configuration:** The API requires caller-managed buffers for keys/values, explicit element sizes, a mutable `count`, an `invalid_key` sentinel for fallback iteration, and a `lookup_and_delete` mode switch.
- **Dependencies/integration/risks:** Includes `<bpf/bpf.h>` for `__u32` and map syscall declarations. Header is intentionally narrow; the main usage constraint is that callers must size buffers exactly and provide a valid sentinel key when non-batch traversal is needed.
