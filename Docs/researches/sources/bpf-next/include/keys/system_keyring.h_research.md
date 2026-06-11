# Research: sources/bpf-next/include/keys/system_keyring.h

Source group: `group-003739-be2b1a7b9462`
Grouped report: `Docs/researches/groups/group-003739-be2b1a7b9462_research.md`

## `sources/bpf-next/include/keys/system_keyring.h`
System-keyring control surface for trusted, secondary, machine, blacklist, revocation, and IMA blacklist keyrings. It exposes many policy helpers whose availability is conditioned on Kconfig symbols, with inline stubs/fallback aliases when disabled; it also defines `enum blacklist_hash_type`. Main risk is behavior varying sharply by build configuration, so call sites must understand the stubbed semantics (`0`, `NULL`, `-ENOKEY`, or aliasing to rejection handlers).
