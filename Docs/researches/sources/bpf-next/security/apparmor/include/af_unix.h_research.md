# Research: sources/bpf-next/security/apparmor/include/af_unix.h

Source group: `group-004192-4b5023ca03d6`
Grouped report: `Docs/researches/groups/group-004192-4b5023ca03d6_research.md`

## `sources/bpf-next/security/apparmor/include/af_unix.h`
Purpose: declarations and helpers for fine-grained AF_UNIX mediation.

Important symbols/configuration: address-shape macros (`is_unix_addr_anon`, `is_unix_addr_fs`, `is_unix_connected`) and prototypes for bind/connect/accept/msg/file permission checks.

Dependencies/integration: consumed by file/socket mediation code and AF_UNIX-specific implementation files not shown here.

Risks: the header guard is incomplete in the visible snippet because `#define __AA_AF_UNIX_H` is missing after `#ifndef`, which would allow multiple inclusion if the file is truly as shown.

Study notes: this header is interface-only; real semantics come from the AF_UNIX implementation and `net.h` peer-label state.
