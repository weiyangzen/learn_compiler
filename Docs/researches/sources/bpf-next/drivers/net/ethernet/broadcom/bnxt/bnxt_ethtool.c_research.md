# Research: sources/bpf-next/drivers/net/ethernet/broadcom/bnxt/bnxt_ethtool.c

Source group: `group-002414-c0f6414ac788`
Grouped report: `Docs/researches/groups/group-002414-c0f6414ac788_research.md`

## `sources/bpf-next/drivers/net/ethernet/broadcom/bnxt/bnxt_ethtool.c`
- Purpose: implements the `bnxt` driver's `ethtool_ops`, covering coalescing, rings/channels, stats/strings, RSS, RX classifier rules, link/FEC/pause/EEE, module EEPROM, self-tests, dumps, NVM flashing, and PTP-facing ethtool hooks.
- Important symbols/config: `bnxt_ethtool_ops`; large stat descriptor tables (`bnxt_port_stats_arr`, `bnxt_port_stats_ext_arr`, per-ring stat string arrays); link-mode translation tables (`bnxt_link_modes`, media/speed enums); firmware/NVM helpers like `bnxt_flash_nvram()`, `bnxt_flash_package_from_fw_obj()`, `bnxt_hwrm_firmware_reset()`.
- Dependencies: heavily uses `bnxt.h`, `bnxt_hwrm.h`, `bnxt_ptp.h`, `bnxt_gso.h`, `bnxt_nvm_defs.h`, `bnxt_fw_hdr.h`, kernel ethtool/netdev APIs, firmware loader, CRC32, PTP, and HWRM request/response structures from `linux/bnxt/hsi.h`.
- Integration role: this is the control-plane surface for userspace; many setters close/reopen the NIC or push HWRM commands, and several features are gated by chip generation, PF/VF role, firmware caps, or interface-up state.
- Risks: string/stat count coupling must stay exact; many paths mutate live device state and rely on reopen success; filter/RSS context code mixes RCU lookups with firmware object lifetime; NVM flashing/reset logic is high impact and firmware-version dependent; link-mode mapping tables are large and easy to desynchronize from new PHY/media definitions.
- Study notes: follow clusters separately rather than linearly: stats enumeration, RX flow classifier handling, RSS contexts, link/FEC translation, NVM/package install path, then self-test/module/PTP support.
