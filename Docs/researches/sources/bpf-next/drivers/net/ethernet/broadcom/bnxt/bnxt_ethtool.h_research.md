# Research: sources/bpf-next/drivers/net/ethernet/broadcom/bnxt/bnxt_ethtool.h

Source group: `group-002414-c0f6414ac788`
Grouped report: `Docs/researches/groups/group-002414-c0f6414ac788_research.md`

## `sources/bpf-next/drivers/net/ethernet/broadcom/bnxt/bnxt_ethtool.h`
- Purpose: small public header for ethtool/NVM helpers shared across the driver.
- Important symbols/config: `struct bnxt_led_cfg`; LED enable macros `BNXT_LED_DFLT_ENA`/`BNXT_LED_DFLT_ENABLES`; reset flag aggregates `BNXT_FW_RESET_AP` and `BNXT_FW_RESET_CHIP`; constants like `BNXT_PXP_REG_LEN`, `BNXT_IP_PROTO_FULL_MASK`, `BNXT_IP_PROTO_WILDCARD`.
- Dependencies: depends on HWRM LED/reset bit definitions from `linux/bnxt/hsi.h` and core driver types from `bnxt.h`.
- Integration role: publishes helpers implemented in `bnxt_ethtool.c` for NVM access, package install, firmware reset, pkg version lookup, and ethtool init/free.
- Risks: contains a duplicated prototype for `bnxt_find_nvram_item()`, which is harmless in C but is maintenance noise; macro-based reset flag composition must track ethtool reset ABI expectations.
- Study notes: use this as the index for which ethtool/NVM helpers are intended cross-file entry points.
