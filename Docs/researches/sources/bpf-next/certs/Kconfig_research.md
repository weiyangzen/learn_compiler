# Research: sources/bpf-next/certs/Kconfig

Source group: `group-000967-46834d6c4eba`
Grouped report: `Docs/researches/groups/group-000967-46834d6c4eba_research.md`

## `sources/bpf-next/certs/Kconfig`
Kconfig menu for kernel certificate/key infrastructure: it controls module-signing key source and type, builtin and secondary trusted keyrings, blacklist/revocation support, extra certificate reservation, and OpenSSL feature probing for ML-DSA. Its integration role is policy and build-time wiring for the `certs/` subtree; risks are strong config interdependencies, toolchain/version gating (`OPENSSL_SUPPORTS_ML_DSA`), and security posture changes caused by enabling broader trust-loading paths.
