# Research: sources/bpf-next/include/uapi/linux/ioam6_genl.h

Source group: `group-003872-abd30db8756d`
Grouped report: `Docs/researches/groups/group-003872-abd30db8756d_research.md`

## `sources/bpf-next/include/uapi/linux/ioam6_genl.h`
- Purpose: generic netlink control/event API for IPv6 IOAM namespaces and schemas.
- Important symbols: family metadata `IOAM6_GENL_NAME`, `IOAM6_GENL_VERSION`; attr enums for namespace/schema data; `IOAM6_MAX_SCHEMA_DATA_LEN`; command enum `IOAM6_CMD_*`; event group name and event attr/type enums.
- Dependencies/integration: control-plane companion to `ioam6.h`; likely used to manage IOAM namespaces/schemas and receive trace events.
- Risks: binary schema payload is size-limited but otherwise opaque here. Events reuse netlink attrs with no structs, so attr typing and nesting discipline matters.
- Study notes: separate management ops (add/del/dump/set-schema) from runtime event notifications.
