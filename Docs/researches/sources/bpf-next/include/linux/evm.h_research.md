# Research: sources/bpf-next/include/linux/evm.h

Source group: `group-003755-b76eda84cea8`
Grouped report: `Docs/researches/groups/group-003755-b76eda84cea8_research.md`

## `sources/bpf-next/include/linux/evm.h`
Extended Verification Module public API. With `CONFIG_EVM`, it exposes key loading, xattr verification/fixing, inode init-security labeling, protected-xattr inspection/serialization, metadata-change checks, and optional ACL classification; without it, most functions return `-EOPNOTSUPP`, `false`, or neutral values, with a special `INTEGRITY_UNKNOWN` path when `CONFIG_INTEGRITY` exists but EVM does not. Dependencies are Linux integrity and xattr infrastructure. Integration is with LSM/integrity-aware filesystems and xattr mutation paths. Risk is policy-sensitive behavior hidden behind config guards: stub returns may make callers think a feature is unsupported rather than failed.
