# Research: sources/bpf-next/certs/blacklist.c

Source group: `group-000967-46834d6c4eba`
Grouped report: `Docs/researches/groups/group-000967-46834d6c4eba_research.md`

## `sources/bpf-next/certs/blacklist.c`
Implements the blacklist key type and keyring, validates hash descriptions (`tbs:`/`bin:` plus lowercase hex), loads built-in blacklisted hashes, optionally supports signed runtime updates, and integrates revocation certificates into the same keyring. Important symbols are `key_type_blacklist`, `mark_hash_blacklisted()`, `is_hash_blacklisted()`, `add_key_to_revocation_list()`, and `blacklist_init()`; dependencies are kernel keyrings, PKCS#7 verification, `blacklist_hashes[]`, and optional X.509/PKCS7 loaders; risks are deliberate `panic()` on initialization failure, the choice to keep the hash in the key description rather than payload, and security-policy differences when `CONFIG_SYSTEM_BLACKLIST_AUTH_UPDATE` is enabled; study the description vetting rules first.
