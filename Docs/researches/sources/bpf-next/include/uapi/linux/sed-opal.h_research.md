# Research: sources/bpf-next/include/uapi/linux/sed-opal.h

Source group: `group-003880-9c7aa1a67ce1`
Grouped report: `Docs/researches/groups/group-003880-9c7aa1a67ce1_research.md`

## `sources/bpf-next/include/uapi/linux/sed-opal.h`
- Purpose: ioctl ABI for TCG Opal self-encrypting drive management.
- Important symbols/config: key/user/lock enums, `struct opal_key`, session/range structs, MBR control structs, geometry/discovery structs, and large ioctl set `IOC_OPAL_*`.
- Dependencies/integration: block/SED management tools use this to configure locking ranges, credentials, secure erase, MBR shadowing, and table reads/writes.
- Risks: many commands carry sensitive key material inline in fixed buffers; wrong `key_type` or `key_len` handling is dangerous. Some members are user pointers stored as integers (`data` in shadow/table/discovery ops).
- Study notes: the API is stateful around “sessions” and locking ranges; `OPAL_MAX_LRS` and range-list structs are central for SUM/range operations.
