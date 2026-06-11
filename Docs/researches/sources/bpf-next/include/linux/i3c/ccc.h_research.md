# Research: sources/bpf-next/include/linux/i3c/ccc.h

Source group: `group-003762-005a6a124636`
Grouped report: `Docs/researches/groups/group-003762-005a6a124636_research.md`

## `sources/bpf-next/include/linux/i3c/ccc.h`
Purpose: definitions for I3C Common Command Codes and their wire-format payloads. Important symbols: CCC ID macros for broadcast/unicast commands, event bits, payload structs (`i3c_ccc_mwl/mrl/getpid/getstatus/...`), test/xtime enums, and generic command containers `i3c_ccc_cmd_payload`, `i3c_ccc_cmd_dest`, `i3c_ccc_cmd`. Dependencies/integration: depends on I3C device definitions and provides the command schema the I3C core/controller drivers use to encode/decode CCC transactions. Risks/study notes: many payload structs are packed protocol objects and endian-sensitive (`__be16` etc.); CCC validity depends on broadcast vs direct addressing, which the macros encode; this file is protocol-definition heavy rather than behavior heavy, so it is a good map for later controller code.
