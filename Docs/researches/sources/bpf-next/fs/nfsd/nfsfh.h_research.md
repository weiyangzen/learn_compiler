# Research: sources/bpf-next/fs/nfsd/nfsfh.h

Source group: `group-003621-e621f6c7ea4b`
Grouped report: `Docs/researches/groups/group-003621-e621f6c7ea4b_research.md`

## `sources/bpf-next/fs/nfsd/nfsfh.h`
- Purpose: defines the on-wire/internal filehandle layout and the `svc_fh` container used throughout knfsd, plus inline helpers for initialization, matching, FSID encoding, write access, hashing, and attribute bookkeeping.
- Important symbols: `struct knfsd_fh`, `struct svc_fh`, FSID enums (`FSID_DEV`, `FSID_NUM`, etc.), `mk_fsid()`, `key_len()`, `fh_init()`, `fh_match()`, `fh_fsid_match()`, `fh_want_write()`, `fh_drop_write()`, `knfsd_fh_hash()`.
- Layout details: first four bytes of `fh_raw` encode `fh_version`, deprecated `fh_auth_type`, `fh_fsid_type`, and filesystem-specific `fh_fileid_type`; remaining bytes contain variable-length FSID and file ID payload. The code explicitly treats fields as host-endian even when contents may be opaque/network-ordered.
- Runtime role: `svc_fh` extends raw FH data with validated `dentry`, `svc_export`, WCC/change-attr state, remount/write protection flags, and per-request behavior bits (`fh_no_wcc`, `fh_no_atomic_attr`, `fh_use_wgather`, `fh_64bit_cookies`).
- Dependencies: includes `exportfs`, `iversion`, NFS protocol headers, and `export.h`; declarations here are consumed heavily by `nfsfh.c`, protocol XDR code, and VFS wrappers.
- Risks: `mk_fsid()` and `key_len()` define protocol-visible binary layouts; any change is wire-format sensitive. The UUID/inode encodings use raw casts/memcpy and assume kernel-side alignment/endianness conventions accepted by existing clients.
- Study notes: read this before `nfsfh.c`. It tells you exactly what pieces `fh_compose()` and `nfsd_set_fh_dentry()` are building and parsing.
