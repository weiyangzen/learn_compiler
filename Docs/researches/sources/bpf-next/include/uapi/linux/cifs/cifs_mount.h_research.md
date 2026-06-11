# Research: sources/bpf-next/include/uapi/linux/cifs/cifs_mount.h

Source group: `group-003868-bd42dbf1e28e`
Grouped report: `Docs/researches/groups/group-003868-bd42dbf1e28e_research.md`

## `sources/bpf-next/include/uapi/linux/cifs/cifs_mount.h`
Purpose: publishes maximum buffer lengths for CIFS mount option strings. Important symbols: `CIFS_MAX_DOMAINNAME_LEN`, `CIFS_MAX_USERNAME_LEN`, `CIFS_MAX_PASSWORD_LEN`, `CIFS_MAX_SHARE_LEN`, `CIFS_NI_MAXHOST`. Dependencies/integration: no struct or ioctl ABI here; this is a shared size contract for mount helpers and consumers of CIFS option parsing. Risks/study notes: values are policy-like limits, so callers should not infer protocol maxima beyond what the comments state.
