# Research: sources/bpf-next/drivers/platform/mellanox/mlxbf-bootctl.h

Source group: `group-003074-56b1fa31b4a9`
Grouped report: `Docs/researches/groups/group-003074-56b1fa31b4a9_research.md`

## `sources/bpf-next/drivers/platform/mellanox/mlxbf-bootctl.h`
- Purpose: Shared ABI-style header defining BlueField boot control SiP/SMC function IDs, reset action values, fuse query selectors, and large-ICM limits.
- Important symbols:
  - SMC IDs: `MLXBF_BOOTCTL_SET/GET_*`, `MLXBF_BOOTCTL_FW_RESET`, `MLXBF_BOOTCTL_{SET,GET,LOCK}_MFG_INFO`, `MLNX_HANDLE_{SET,GET}_ICM_INFO`, `MLNX_HANDLE_OS_UP`, `MLNX_HANDLE_GET_RTC_LOW_BATT`.
  - Service discovery/versioning: `MLXBF_BOOTCTL_SIP_SVC_*`, `MLXBF_BOOTCTL_SVC_VERSION_{MAJOR,MINOR}`.
  - Boot mode values: `MLXBF_BOOTCTL_EXTERNAL`, `MLXBF_BOOTCTL_EMMC`, `MLNX_BOOTCTL_SWAP_EMMC`, `MLXBF_BOOTCTL_EMMC_LEGACY`, `MLXBF_BOOTCTL_NONE`.
  - Large ICM constraints: `MLXBF_LARGE_ICMC_SIZE_{MIN,MAX,GRANULARITY}`.
- Dependencies/configuration:
  - Pure macro header; consumed directly by `mlxbf-bootctl.c`.
- Integration role:
  - Defines the firmware ABI contract that sysfs handlers depend on.
- Risks:
  - ABI drift here would break runtime semantics without compiler help.
  - Naming is slightly inconsistent (`MLNX_*` vs `MLXBF_*`), which makes grepping/error review easier to miss.
- Study notes:
  - Treat as firmware-interface documentation embedded in code; comments explain reset-action persistence and secure-boot/fuse query semantics.
