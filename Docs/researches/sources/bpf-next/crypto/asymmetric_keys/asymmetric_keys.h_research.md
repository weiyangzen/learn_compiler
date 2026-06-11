# Research: sources/bpf-next/crypto/asymmetric_keys/asymmetric_keys.h

Source group: `group-000969-c12752b6497d`
Grouped report: `Docs/researches/groups/group-000969-c12752b6497d_research.md`

## `sources/bpf-next/crypto/asymmetric_keys/asymmetric_keys.h`
- Purpose: small internal header for asymmetric-key helpers shared across files in this directory.
- Important symbols: declarations for `asymmetric_key_hex_to_key_id()`, `__asymmetric_key_hex_to_key_id()`, and `asymmetric_key_eds_op()`.
- Dependencies/integration: includes `<keys/asymmetric-type.h>` and provides internal linkage glue between restriction logic, key matching, and key operation dispatch.
- Risks: none in the header itself beyond relying on consistent `struct asymmetric_key_id` layout from the external keys API.
- Study notes: this header is intentionally minimal; most subsystem contracts live in public kernel headers or the local parser headers.
