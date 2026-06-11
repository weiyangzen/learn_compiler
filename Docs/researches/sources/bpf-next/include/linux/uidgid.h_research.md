# Research: sources/bpf-next/include/linux/uidgid.h

Source group: `group-003820-e9cb1968c80b`
Grouped report: `Docs/researches/groups/group-003820-e9cb1968c80b_research.md`

## `sources/bpf-next/include/linux/uidgid.h`
Purpose: kernel-facing UID/GID abstraction layer that separates internal `kuid_t`/`kgid_t` values from userspace `uid_t`/`gid_t`, mainly to make user-namespace remapping explicit and type-checked. Important symbols: `KUIDT_INIT`, `KGIDT_INIT`, `GLOBAL_ROOT_UID/GID`, `INVALID_UID/GID`, comparison/validity helpers, and the namespace conversion API `make_kuid/make_kgid`, `from_kuid/from_kgid`, plus `*_munged` overflow handling via `overflowuid/overflowgid`. Integration depends on `CONFIG_MULTIUSER` and `CONFIG_USER_NS`: without them, values collapse to raw IDs or zero, so call sites must not assume namespace translation or even real stored values in all builds. Study note/risk: this header is policy-significant for credential code; misuse usually shows up as bypassing namespace mappings, comparing raw ids, or treating invalid `-1` as a normal identity.
