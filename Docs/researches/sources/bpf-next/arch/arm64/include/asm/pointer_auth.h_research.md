# Research: sources/bpf-next/arch/arm64/include/asm/pointer_auth.h

Source group: `group-000729-8d3c872ce2cd`
Grouped report: `Docs/researches/groups/group-000729-8d3c872ce2cd_research.md`

## `sources/bpf-next/arch/arm64/include/asm/pointer_auth.h`
Purpose: pointer-authentication key storage and key-switch plumbing. It defines user/kernel PAC key structs, key init/install helpers, prctl-facing prototypes, and `ptrauth_enable()` which flips SCTLR bits for enabled key classes. Integration: embedded in `thread_struct` and used on context switch/exec/suspend paths; study note: `ptrauth_keys_init_user()` seeds `apia` too, but `ptrauth_keys_install_user()` only installs `APIB/APDA/APDB/APGA`, so the APIA path is worth tracing in implementation code.
