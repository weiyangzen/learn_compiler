# Research: sources/bpf-next/fs/smb/server/smb2ops.c

Source group: `group-003669-e8e093a8a44a`
Grouped report: `Docs/researches/groups/group-003669-e8e093a8a44a_research.md`

## `sources/bpf-next/fs/smb/server/smb2ops.c`
- Purpose: defines SMB2/SMB3 dialect capability tables, per-dialect operation vectors, command dispatch tables, and tunable max I/O/credit settings.
- Important symbols: `smb21_server_values`, `smb30_server_values`, `smb302_server_values`, `smb311_server_values`; ops tables `smb2_0_server_ops`, `smb3_0_server_ops`, `smb3_11_server_ops`; dispatch table `smb2_0_server_cmds`; and init functions `init_smb2_1_server`, `init_smb3_0_server`, `init_smb3_02_server`, `init_smb3_11_server`.
- Dependencies: auth/signing/encryption helpers, server globals (`server_conf.flags`), stats, and all command handlers referenced in `smb2_0_server_cmds`.
- Integration role: this is the protocol-plug-in layer consumed by connections and the generic request engine in `server.c`. It selects dialect capabilities, crypto behavior, and which commands are implemented.
- Risks: capability bits are negotiated from both global config and client caps; mistakes here change on-wire behavior. The SMB3.0 encryption logic sets encryption capability in two branches, so readers need to examine precedence carefully. Dispatch table completeness determines which SMB2 commands are reachable.
- Study notes: start here to understand dialect differences: lease context sizes, durable handle support, signing algorithms, encryption hooks, and feature flags are all encoded in these tables.
