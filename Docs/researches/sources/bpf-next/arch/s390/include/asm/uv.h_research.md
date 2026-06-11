# Research: sources/bpf-next/arch/s390/include/asm/uv.h

Source group: `group-000866-c9761095e10f`
Grouped report: `Docs/researches/groups/group-000866-c9761095e10f_research.md`

## `sources/bpf-next/arch/s390/include/asm/uv.h`
Large Ultravisor interface header defining UVC command/feature IDs, dozens of packed control blocks, low-level `uv_call*()` wrappers, higher-level helpers (`uv_cmd_nodata`, `uv_list_secrets`, `uv_set_shared`, `uv_remove_shared`), and capability state in `uv_info`. Integration spans protected virtualization, secure storage, attestation, secret management, and dump flows; the strongest visible risk is that failed share/unshare calls intentionally panic because memory-sharing correctness is treated as a hard security boundary.
