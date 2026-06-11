# Research: sources/bpf-next/fs/smb/client/Makefile

Source group: `group-003657-28d8fa5e6dc9`
Grouped report: `Docs/researches/groups/group-003657-28d8fa5e6dc9_research.md`

## `sources/bpf-next/fs/smb/client/Makefile`
- Purpose: Kbuild recipe for the CIFS client module, including generated sources and feature-conditional objects.
- Important symbols/configuration: `cifs-y` lists the core client objects; feature toggles append objects for xattrs, SPNEGO, DFS, SWN, FS-Cache, SMB Direct, rootfs, compression, and legacy SMB1 support; Perl generators create SMB1/SMB2 status mapping tables; KUnit tests build separate objects.
- Dependencies: generated ASN.1 outputs (`cifs_spnego_negtokeninit.asn1.c/.h`), Perl scripts `gen_smb1_mapping` / `gen_smb2_mapping`, and a shared SMB2 status header from `../common/`.
- Integration role: reveals which source files are core versus optional and which pieces are generated during the build.
- Risks: generated error-map tables are build-time artifacts, so debugging status handling often requires understanding the generator inputs rather than just checked-in C; SMB1 code is entirely compiled out without `CONFIG_CIFS_ALLOW_INSECURE_LEGACY`.
- Study notes: `ccflags-y += -I$(src)` exists for trace events; `targets += ...` delegates cleanup/tracking to Kbuild.
