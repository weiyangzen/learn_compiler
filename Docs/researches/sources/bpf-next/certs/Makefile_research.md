# Research: sources/bpf-next/certs/Makefile

Source group: `group-000967-46834d6c4eba`
Grouped report: `Docs/researches/groups/group-000967-46834d6c4eba_research.md`

## `sources/bpf-next/certs/Makefile`
Build rules for generating blacklist hash lists, extracting DER cert blobs, auto-generating module-signing keys, and compiling the various certificate binary blobs used by assembly stubs. Important pieces are the `check_and_copy_blacklist_hash_list` rule, `extract-cert` host tool usage, the conditional `signing_key.pem` generation path, and PKCS#11 URI handling; risks are build-environment sensitivity (OpenSSL/libcrypto/pkg-config), generated-file coupling, and silent behavior differences depending on whether the module-signing key path is left at its default.
