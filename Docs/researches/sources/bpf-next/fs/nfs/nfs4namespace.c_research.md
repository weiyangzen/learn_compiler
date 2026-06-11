# Research: sources/bpf-next/fs/nfs/nfs4namespace.c

Source group: `group-003612-6087c457c97d`
Grouped report: `Docs/researches/groups/group-003612-6087c457c97d_research.md`

## `sources/bpf-next/fs/nfs/nfs4namespace.c`
Purpose: NFSv4 namespace/referral handling: pathname conversion, security negotiation on `WRONGSEC`, referral following, and transport replacement for migration.

Important symbols/configuration:
- Path helpers: `nfs4_pathname_len`, `nfs4_pathname_string`, `nfs_path_component`, `nfs4_path`.
- Validation: `nfs4_validate_fspath` checks that server-reported `fs_root` prefixes the current path.
- Name/address resolution: `nfs_parse_server_name` tries `rpc_pton`, universal address parsing, then DNS.
- Security negotiation: `nfs_find_best_sec`, `nfs4_negotiate_security`.
- Referral flow: `try_location`, `nfs_follow_referral`, `nfs_do_refmount`, `nfs4_submount`.
- Migration flow: `nfs4_try_replacing_one_location`, `nfs4_replace_transport`.

Dependencies:
- NFS mount context/state from `internal.h` and `nfs4_fs.h`.
- RPC address and auth helpers.
- `nfs4_proc_fs_locations`, `nfs4_proc_secinfo`, `nfs4_update_server`.

Integration role: this file handles namespace indirection and server movement, bridging protocol-level fs_locations/secinfo results into new mount contexts or transport changes.

Risks:
- Path-prefix validation is security-sensitive; incorrect normalization would make referrals unsafe.
- Multi-server location iteration mixes hostname parsing, address resolution, and mount retries.
- Security flavor negotiation clones RPC clients and must verify usable credentials, not just flavor support.

Study notes: the referral path is `nfs4_submount` -> `nfs_do_refmount` -> `nfs_follow_referral` -> `try_location`. The migration path is separate and ends in `nfs4_update_server`.
