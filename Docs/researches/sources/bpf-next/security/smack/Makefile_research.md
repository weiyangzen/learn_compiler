# Research: sources/bpf-next/security/smack/Makefile

Source group: `group-004202-20c0a02947de`
Grouped report: `Docs/researches/groups/group-004202-20c0a02947de_research.md`

## `sources/bpf-next/security/smack/Makefile`
Purpose: build composition for the Smack LSM objects.

Important symbols/configuration: `obj-$(CONFIG_SECURITY_SMACK) := smack.o`; base objects are `smack_lsm.o smack_access.o smackfs.o`; `smack_netfilter.o` is added only with `CONFIG_SECURITY_SMACK_NETFILTER`.

Dependencies: tied directly to Kconfig symbols from `security/smack/Kconfig`.

Integration role: defines which implementation files participate in the final Smack kernel object and which optional network labeling path is compiled.

Risks: build-time omission is semantic omission; optional networking enforcement code simply does not exist without the config.

Study notes: useful for scoping the visible subset: `smack_access.c` and `smack.h` are core, while netfilter labeling is optional.
