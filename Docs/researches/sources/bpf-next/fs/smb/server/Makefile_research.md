# Research: sources/bpf-next/fs/smb/server/Makefile

Source group: `group-003668-6eb8fe4f0d6f`
Grouped report: `Docs/researches/groups/group-003668-6eb8fe4f0d6f_research.md`

## `sources/bpf-next/fs/smb/server/Makefile`
- Purpose: build graph for the `ksmbd` kernel module.
- Important symbols/config: `obj-$(CONFIG_SMB_SERVER) += ksmbd.o`, the `ksmbd-y` object list, ASN.1 generated-object dependencies, and optional `transport_rdma.o` / `proc.o`.
- Dependencies: generated ASN.1 C/H files for SPNEGO tokens are explicit prerequisites for `asn1.o` and the decoder objects.
- Integration role: defines the server’s link composition and conditional feature objects.
- Risks: build correctness depends on generated ASN.1 artifacts existing and matching the parser callbacks in `asn1.c`; optional objects are tightly tied to Kconfig symbols.
- Study notes: the module is split into protocol, auth, VFS, transport, management, and ASN.1/SPNEGO layers; `smb_common.o` bridges common/shared SMB logic into server code.
