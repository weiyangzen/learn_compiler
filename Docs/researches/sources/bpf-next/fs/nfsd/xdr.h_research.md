# Research: sources/bpf-next/fs/nfsd/xdr.h

Source group: `group-003622-50e999d86499`
Grouped report: `Docs/researches/groups/group-003622-50e999d86499_research.md`

## `sources/bpf-next/fs/nfsd/xdr.h`
Purpose: base NFS server-side XDR type definitions for older NFSD procedures plus shared encode/decode declarations. It mostly formalizes RPC argument/result layout in C structs.

Important symbols/configuration: request structs such as `nfsd_sattrargs`, `nfsd_diropargs`, `nfsd_readargs`, `nfsd_writeargs`, and result structs like `nfsd_attrstat`, `nfsd_diropres`, `nfsd_readres`, `nfsd_readdirres`, `nfsd_statfsres`. `union nfsd_xdrstore` is the per-request scratch/storage union, with `NFS2_SVC_XDRSIZE` defining service memory requirements.

Dependencies/integration: uses `svc_fh`, `xdr_buf`, `xdr_stream`, `kstat`, `kstatfs`, and `readdir_cd`; decode/encode helpers declared here are the bridge between RPC unmarshalling and the VFS helpers in `vfs.c`. Readdir response structs already embed encoder state (`xdr_stream`, `xdr_buf`) and cookie bookkeeping.

Risks: these structs are protocol-shape definitions, so field widths and signedness are important. `nfsd_writeargs`/`nfsd_symlinkargs` embed payload/buffer fragments, implying external lifetime and page management constraints. The scratch union size is part of service stack sizing, so additions increase per-request memory.

Study notes: this file is best read as the NFSv2/common baseline; compare it with `xdr3.h` and `xdr4.h` to see how protocol generation increases state richness.
