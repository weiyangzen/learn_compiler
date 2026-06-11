# Research: sources/bpf-next/fs/smb/Kconfig

Source group: `group-003657-28d8fa5e6dc9`
Grouped report: `Docs/researches/groups/group-003657-28d8fa5e6dc9_research.md`

## `sources/bpf-next/fs/smb/Kconfig`
- Purpose: top-level SMB subtree configuration aggregator.
- Important symbols/configuration: sources client, server, and RDMA sub-Kconfigs; `SMBFS` is a hidden tristate that defaults on when either `CIFS` or `SMB_SERVER` is enabled; `SMB_KUNIT_TESTS` provides shared SMB KUnit enablement gated by `SMBFS && KUNIT`.
- Dependencies: subordinate Kconfig files under `fs/smb/client`, `server`, and `smbdirect`.
- Integration role: establishes umbrella build toggles so shared SMB code/tests can exist independently of client/server selection details.
- Risks: default propagation means enabling client or server implicitly enables `SMBFS`; test config is developer-oriented and should not be assumed in production kernels.
- Study notes: this file is mostly policy and composition, not feature logic.
