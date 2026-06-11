# Research: sources/bpf-next/drivers/net/ethernet/broadcom/bnx2x/Makefile

Source group: `group-002404-553c4ca412c2`
Grouped report: `Docs/researches/groups/group-002404-553c4ca412c2_research.md`

## `sources/bpf-next/drivers/net/ethernet/broadcom/bnx2x/Makefile`
- Purpose: Kbuild manifest for the `bnx2x` Broadcom/QLogic 10GbE driver.
- Important symbols/configuration:
  - `obj-$(CONFIG_BNX2X) += bnx2x.o` gates the whole driver on kernel config.
  - `bnx2x-y := ...` defines the always-built object list: `bnx2x_main.o`, `bnx2x_link.o`, `bnx2x_cmn.o`, `bnx2x_ethtool.o`, `bnx2x_stats.o`, `bnx2x_dcb.o`, `bnx2x_sp.o`, `bnx2x_self_test.o`.
  - `bnx2x-$(CONFIG_BNX2X_SRIOV) += bnx2x_vfpf.o bnx2x_sriov.o` adds SR-IOV support conditionally.
- Dependencies: standard kernel Kbuild variable composition; file-level module split implies major subsystems are separated by function.
- Integration role: shows `bnx2x_cmn.c` is shared core logic, while SR-IOV code is optional and link/stats/DCB/slowpath are separate compilation units.
- Risks: build-time feature skew matters; code paths behind `CONFIG_BNX2X_SRIOV` must also be protected in headers/C files to avoid unresolved references.
- Study note: this file is the quickest map of subsystem boundaries for the driver.
