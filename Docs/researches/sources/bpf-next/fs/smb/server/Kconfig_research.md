# Research: sources/bpf-next/fs/smb/server/Kconfig

Source group: `group-003668-6eb8fe4f0d6f`
Grouped report: `Docs/researches/groups/group-003668-6eb8fe4f0d6f_research.md`

## `sources/bpf-next/fs/smb/server/Kconfig`
- Purpose: kernel configuration entrypoints for enabling the ksmbd SMB3 server and optional features.
- Important symbols/config: `SMB_SERVER`, `SMB_SERVER_SMBDIRECT`, `SMB_SERVER_CHECK_CAP_NET_ADMIN`, `SMB_SERVER_KERBEROS5`.
- Dependencies: `SMB_SERVER` depends on `INET`, `MULTIUSER`, `FILE_LOCKING`; selects a large crypto/NLS/ASN.1 stack. SMB Direct adds `INFINIBAND` dependencies.
- Integration role: controls which codepaths compile and which protocol/security features are available, especially RDMA and Kerberos/SPNEGO behavior.
- Risks: feature surface is partly compile-time. For example, disabling `SMB_SERVER_KERBEROS5` changes fixed GSS blob content and removes Kerberos auth support entirely; enabling SMB Direct without full RDMA stack would be invalid.
- Study notes: help text shows ksmbd is paired with userspace `ksmbd-tools`; the kernel server is not standalone for configuration/auth management.
