# Research: sources/bpf-next/certs/extract-cert.c

Source group: `group-000967-46834d6c4eba`
Grouped report: `Docs/researches/groups/group-000967-46834d6c4eba_research.md`

## `sources/bpf-next/certs/extract-cert.c`
Host utility that extracts X.509 certificates in DER form from either PEM files or PKCS#11 URIs, supporting OpenSSL 3 providers or legacy PKCS#11 engines depending on build environment. Important symbols are `write_cert()`, `load_cert_pkcs11()`, and `main()`’s PEM loop; dependencies are OpenSSL BIO/PEM/STORE APIs plus local `ssl-common.h`; risks are version-specific OpenSSL code paths, environment-variable PIN handling for the engine backend, and the PEM read loop’s reliance on `PEM_R_NO_START_LINE` as the normal termination signal.
