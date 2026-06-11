# Research: sources/bpf-next/net/nfc/Makefile

Source group: `group-004118-95e2571b4dd5`
Grouped report: `Docs/researches/groups/group-004118-95e2571b4dd5_research.md`

## `sources/bpf-next/net/nfc/Makefile`
Build manifest for the NFC core subtree. It defines the objects making up the base subsystem and the optional digital stack.

Important configuration: `obj-$(CONFIG_NFC) += nfc.o`, `obj-$(CONFIG_NFC_DIGITAL) += nfc_digital.o`, and subdirectories for `nci/` and `hci/`. `nfc-objs` aggregates `core.o`, `netlink.o`, `af_nfc.o`, raw socket support, and LLCP components; `nfc_digital-objs` aggregates the visible digital implementation files.

Dependencies/integration: directly mirrors `Kconfig` selections. The composition shows that `af_nfc.c` and `core.c` are not standalone modules; they are linked into the `nfc` core image.

Risks/study notes: useful for scoping link-time dependencies and exported symbol providers. Missing objects like `netlink.o`/LLCP are intentionally outside this prompt, so avoid inferring their internals.
