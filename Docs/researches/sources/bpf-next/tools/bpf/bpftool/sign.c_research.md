# Research: sources/bpf-next/tools/bpf/bpftool/sign.c

Source group: `group-004417-432078b6e5b9`
Grouped report: `Docs/researches/groups/group-004417-432078b6e5b9_research.md`

## `sources/bpf-next/tools/bpf/bpftool/sign.c`
- Purpose: OpenSSL-backed helpers for program signing and certificate registration used by loader/signing flows.
- Important symbols: `read_private_key()`, `read_x509()`, `register_session_key()`, `bpftool_prog_sign()`, and `DISPLAY_OSSL_ERR` for conditional OpenSSL error draining.
- Dependencies/integration: depends on OpenSSL BIO/EVP/PEM/CMS APIs, Linux keyring syscall `add_key`, and globals from `main.h` such as `private_key_path` and `cert_path`. `prog.c:try_loader()` calls both signing and key registration.
- Risks/study notes: encoding detection for X.509 is heuristic; signatures are detached CMS with explicit options, so interoperability depends on kernel expectations. Error handling is mostly negative errno-style but mixed with OpenSSL state, so debugging failed signing usually requires following both return codes and queued OpenSSL errors.
