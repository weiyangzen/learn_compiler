# Research: sources/bpf-next/fs/verity/signature.c

Source group: `group-003682-34429301e140`
Grouped report: `Docs/researches/groups/group-003682-34429301e140_research.md`

## `sources/bpf-next/fs/verity/signature.c`
Purpose: optional verification of builtin fs-verity signatures against a kernel keyring, plus optional runtime policy requiring signatures.

- Important symbols: global `fsverity_require_signatures`; `.fs-verity` keyring; `fsverity_verify_signature()` which formats the digest into `struct fsverity_formatted_digest`, calls `verify_pkcs7_signature()`, then exposes successful signatures to LSMs via `security_inode_setintegrity()`; `fsverity_init_signature()` allocates the keyring.
- Dependencies: keyring infrastructure, PKCS#7 verification, credentials, and LSM hooks.
- Integration role: plugs authenticity checks into `fsverity_create_info()` and later policy engines. It is optional but can hard-fail unsigned files if configured.
- Risks: empty keyring handling intentionally rejects signed files with `-ENOKEY` to avoid unnecessary PKCS#7 parser exposure. Policy semantics are security-sensitive, and comments explicitly warn against casual use.
- Study notes: note the distinction between “signature absent but not required” and “signature present but unverifiable”; both are surfaced differently and can matter to LSM consumers.
