# Research: sources/bpf-next/security/apparmor/include/crypto.h

Source group: `group-004192-4b5023ca03d6`
Grouped report: `Docs/researches/groups/group-004192-4b5023ca03d6_research.md`

## `sources/bpf-next/security/apparmor/include/crypto.h`
Purpose: public hashing API with config-dependent stubs.

Important symbols/configuration: when `CONFIG_SECURITY_APPARMOR_HASH` is disabled, hash helpers inline to no-op/zero-return stubs.

Dependencies/integration: consumers can call hash helpers unconditionally and rely on compile-time stubbing.

Risks: callers must not assume returned hashes are non-NULL unless hashing is enabled.

Study notes: this header cleanly isolates optional hashing support from the rest of the subsystem.
