# Research: sources/bpf-next/drivers/md/dm-verity-verify-sig.c

Source group: `group-002091-643f69226950`
Grouped report: `Docs/researches/groups/group-002091-643f69226950_research.md`

## `sources/bpf-next/drivers/md/dm-verity-verify-sig.c`
- Purpose: root-hash signature verification support for dm-verity, including key lookup, option parsing, verification against kernel/platform/custom keyrings, and module-level keyring setup.
- Important symbols/configuration: module params `keyring_unsealed` and `require_signatures`; private keyring `dm_verity_keyring`; `verity_verify_sig_parse_opt_args()` handles `root_hash_sig_key_desc` by fetching a user key payload into `dm_verity_sig_opts`; `verity_verify_root_hash()` verifies PKCS#7 signatures against secondary/platform/custom keyrings depending on config and availability.
- Key lifecycle: `dm_verity_verify_sig_init()` allocates `.dm-verity` keyring and optionally seals it with `keyring_restrict()`; `dm_verity_verify_sig_exit()` revokes and drops it.
- Dependencies: kernel keyring/user-key APIs, `verify_pkcs7_signature()`, and dm-verity option structures.
- Integration role: constructor-time extension invoked from `dm-verity-target.c`; also supports mandatory signature enforcement via module parameter even when no per-target sig option is provided.
- Risks: signature bytes are copied from a user key payload, so option parsing can fail due to revoked/missing keys or allocation failure; enforcement policy depends on runtime module params and Kconfig.
- Study notes: distinguish three trust sources in `verity_verify_root_hash()`: configured system keyrings, optional platform keyring fallback, and the module-owned `.dm-verity` keyring.
