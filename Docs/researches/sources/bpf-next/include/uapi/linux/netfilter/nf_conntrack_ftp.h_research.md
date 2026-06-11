# Research: sources/bpf-next/include/uapi/linux/netfilter/nf_conntrack_ftp.h

Source group: `group-003875-fb570dcf50c2`
Grouped report: `Docs/researches/groups/group-003875-fb570dcf50c2_research.md`

## `sources/bpf-next/include/uapi/linux/netfilter/nf_conntrack_ftp.h`
- Purpose: Exposes FTP helper/parser event types to userspace.
- Important symbols/deps: `enum nf_ct_ftp_type` with `PORT`, `PASV`, `EPRT`, `EPSV`.
- Integration/risk/study notes: Tiny helper-specific vocabulary header; its value is mainly in ctnetlink or helper configuration interoperability.
