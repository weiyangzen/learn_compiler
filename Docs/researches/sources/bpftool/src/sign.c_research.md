# Research: sources/bpftool/src/sign.c

Source group: `group-004686-f86e637e0e7d`
Grouped report: `Docs/researches/groups/group-004686-f86e637e0e7d_research.md`

## `sources/bpftool/src/sign.c`
- Purpose: Signs loader-generated program instruction blobs using OpenSSL CMS and optionally registers the signing cert in the session keyring.
- Important symbols/configuration: `read_private_key()`, `read_x509()`, `register_session_key()`, `bpftool_prog_sign()`, `DISPLAY_OSSL_ERR`.
- Dependencies/integration: Used from `prog.c` loader path; depends on OpenSSL EVP/CMS/X509 APIs and Linux `add_key`.
- Risks and study notes: Certificate parsing autodetects PEM vs DER heuristically from first bytes; signature buffer sizing is caller-provided; error reporting is best-effort through OpenSSL’s error queue.
