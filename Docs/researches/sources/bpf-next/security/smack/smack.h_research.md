# Research: sources/bpf-next/security/smack/smack.h

Source group: `group-004202-20c0a02947de`
Grouped report: `Docs/researches/groups/group-004202-20c0a02947de_research.md`

## `sources/bpf-next/security/smack/smack.h`
Purpose: primary Smack data-structure and API header covering labels, per-object blobs, rule records, network labeling structures, audit helpers, and inline accessors into LSM blobs.

Important symbols/configuration: `struct smack_known` is the central shared-label object with secid, NetLabel secattr, and rule list; per-object blobs include `superblock_smack`, `socket_smack`, `inode_smack`, and `task_smack`; access bits include `MAY_TRANSMUTE`, `MAY_LOCK`, `MAY_BRINGUP`, and derived `MAY_DELIVER`; label constants include `SMK_LABELLEN`, `SMK_LONGLABEL`, and CIPSO defaults. Preprocessor flags `SMACK_IPV6_PORT_LABELING` and `SMACK_IPV6_SECMARK_LABELING` derive from IPv6/netfilter configs.

Dependencies: Linux LSM, networking, audit, IPC/message types, NetLabel, and config-driven feature branches.

Integration role: shared ABI for Smack implementation files. It defines how credentials, inodes, sockets, IPC objects, and keys carry Smack state and exposes the helpers used by access-control code.

Risks: many semantics are compile-time gated. Shared labels are pointer-identity objects that are never modified or deleted in place, so callers rely on address equality for fast comparisons. Blob accessor helpers assume correct `smack_blob_sizes` offsets.

Study notes: read this before `smack_access.c`; it explains why comparisons often use pointer equality and how special labels like `"*"`, `"^"`, `"_"`, `"@"`, and `"?"` are treated.
