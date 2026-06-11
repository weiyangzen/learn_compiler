# Research: sources/bpf-next/fs/xfs/libxfs/xfs_quota_defs.h

Source group: `group-003690-003b4963e383`
Grouped report: `Docs/researches/groups/group-003690-003b4963e383_research.md`

## `sources/bpf-next/fs/xfs/libxfs/xfs_quota_defs.h`
Purpose: shared quota-type/flag definitions, log reservation sizing, quota helper mappings, and dquot-related declarations.

Important symbols/configuration:
- Types: `xfs_qcnt_t`, `xfs_dqtype_t`.
- Quota flags/macros: `XFS_UQUOTA_*`, `XFS_GQUOTA_*`, `XFS_PQUOTA_*`, `XFS_ALL_QUOTA_*`, `XFS_IS_*`.
- Transaction option flags: `XFS_QMOPT_*`, plus aliases `XFS_TRANS_DQ_*`.
- `XFS_DQUOT_LOGRES`: worst-case dquot logging reservation for up to six dquots.
- Metadir integration helpers: `xfs_dqinode_path`, `xfs_dqinode_metafile_type`.
- Declarations for dquot verification, disk timestamp conversion, and metadir quota-inode load/create/link helpers.

Dependencies:
- Connects quota code to log format (`struct xfs_dq_logformat`) and metadata-directory/metafile abstractions.

Integration role:
- Central shared constants for quota accounting/enforcement and quota-inode placement in the metadata namespace.
- Exposes the policy bridge from quota type to metadata-file identity.

Risks:
- Reservation constant is intentionally pessimistic and based on cross-inode rename worst cases.
- Helper switches assert on unsupported quota types; call sites must sanitize type input.

Study notes:
- This file shows quota inodes are now treated as metadata files within the metadir framework.
- The flag namespace separates persistent quota state from transient transaction-option flags.
