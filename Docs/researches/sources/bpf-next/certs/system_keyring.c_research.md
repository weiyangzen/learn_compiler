# Research: sources/bpf-next/certs/system_keyring.c

Source group: `group-000967-46834d6c4eba`
Grouped report: `Docs/researches/groups/group-000967-46834d6c4eba_research.md`

## `sources/bpf-next/certs/system_keyring.c`
Initializes builtin/secondary/machine/platform trusted keyrings, defines restriction callbacks for certificate admission, loads compiled-in certificate blobs, and provides PKCS#7 signature verification entry points for system data. Important symbols are `restrict_link_by_*`, `system_trusted_keyring_init()`, `load_module_cert()`, `load_system_certificate_list()`, `verify_pkcs7_message_sig()`, and `verify_pkcs7_signature()`; dependencies are keyring/asymmetric/X.509/PKCS#7 subsystems plus config-controlled machine/platform keyrings; risks are fail-hard initialization via `panic()`, nuanced trust-source selection through special sentinel values, and revocation handling that must stay aligned with `blacklist.c`; study the restriction functions before the verification helpers.
