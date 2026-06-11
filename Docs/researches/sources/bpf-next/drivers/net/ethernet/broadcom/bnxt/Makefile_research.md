# Research: sources/bpf-next/drivers/net/ethernet/broadcom/bnxt/Makefile

Source group: `group-002412-706cff7d7cb0`
Grouped report: `Docs/researches/groups/group-002412-706cff7d7cb0_research.md`

## `sources/bpf-next/drivers/net/ethernet/broadcom/bnxt/Makefile`
- Purpose: Kbuild manifest for the `bnxt` Ethernet driver; it defines the composite module/object list for `bnxt_en.o`.
- Important symbols/configuration:
  - Top-level enablement: `obj-$(CONFIG_BNXT) += bnxt_en.o`.
  - Core object list: `bnxt.o`, `bnxt_hwrm.o`, `bnxt_sriov.o`, `bnxt_ethtool.o`, `bnxt_dcb.o`, `bnxt_ulp.o`, `bnxt_xdp.o`, `bnxt_ptp.o`, `bnxt_vfr.o`, `bnxt_devlink.o`, `bnxt_dim.o`, `bnxt_coredump.o`, `bnxt_gso.o`.
  - Optional feature objects:
    - `CONFIG_BNXT_FLOWER_OFFLOAD` -> `bnxt_tc.o`
    - `CONFIG_DEBUG_FS` -> `bnxt_debugfs.o`
    - `CONFIG_BNXT_HWMON` -> `bnxt_hwmon.o`
- Dependencies visible here:
  - Linux Kbuild object-composition syntax.
  - Driver feature selection is entirely Kconfig-driven in this file.
- Integration role:
  - This file is the assembly point for the driver’s functional split: HWRM control path, SR-IOV, ethtool, DCB, XDP, PTP, devlink, DIM, coredump, GSO, and optional TC/debugfs/hwmon support.
  - It determines which implementation units are linked into the final `bnxt_en` module for a given kernel configuration.
- Risks:
  - Build and runtime capabilities diverge based on Kconfig; missing optional objects can change available interfaces substantially.
  - Feature coupling is implicit: if a source file assumes symbols from an optional unit without proper `#ifdef` or stub handling, configuration-specific build breaks can occur.
  - The dense one-line `bnxt_en-y` list makes object inventory easy to miss during review.
- Study notes:
  - Use this file as the entry map for subsystem-focused reading; start with `bnxt.o` and then branch into feature objects named here.
  - Cross-check Kconfig definitions for `CONFIG_BNXT*` to understand which codepaths are mandatory vs optional.
