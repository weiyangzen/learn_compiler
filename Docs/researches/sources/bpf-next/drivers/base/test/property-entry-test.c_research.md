# Research: sources/bpf-next/drivers/base/test/property-entry-test.c

Source group: `group-001058-bb614553469c`
Grouped report: `Docs/researches/groups/group-001058-bb614553469c_research.md`

## `sources/bpf-next/drivers/base/test/property-entry-test.c`
- Purpose: KUnit tests for the property-entry API using software nodes as the backing fwnode implementation.
- Important symbols/config: tests for scalar and array numeric properties, string properties, booleans, inline-copy behavior, and reference properties (`PROPERTY_ENTRY_REF*`, `SOFTWARE_NODE_REFERENCE`).
- Dependencies: `fwnode_create_software_node()`, property/fwnode read helpers, software-node registration group APIs.
- Integration role: exercises the property-entry copy/read semantics that `swnode.c` implements and other property consumers depend on.
- Risks/study notes: tests intentionally validate cross-size counting behavior (for example counting a `u64` blob as `u16` elements); reference tests cover indexed and padded args but not malformed reference storage cases.
