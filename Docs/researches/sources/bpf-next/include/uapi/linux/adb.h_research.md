# Research: sources/bpf-next/include/uapi/linux/adb.h

Source group: `group-003865-d170ec092894`
Grouped report: `Docs/researches/groups/group-003865-d170ec092894_research.md`

## `sources/bpf-next/include/uapi/linux/adb.h`
- Purpose: Apple Desktop Bus command and packet-kind constants.
- Important symbols/configuration: command encoders `ADB_FLUSH`, `ADB_WRITEREG`, `ADB_READREG`; default device IDs (`ADB_KEYBOARD`, `ADB_MOUSE`, etc.); packet kinds (`ADB_PACKET`, `CUDA_PACKET`, `PMU_PACKET`, etc.); `ADB_QUERY_GETDEVINFO`.
- Dependencies/integration: standalone constant header for old ADB driver/userspace coordination.
- Risks: no structs or size/versioning, so semantics live entirely in numeric encodings and comments.
- Study notes: most of the value is historical protocol encoding, especially the bit-packed command byte layout.
