# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/api/rs.h

Source group: `group-002805-13f50682cd15`
Grouped report: `Docs/researches/groups/group-002805-13f50682cd15_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/api/rs.h`
Rate-scaling and link-quality ABI plus helper declarations for interpreting `rate_n_flags`.

- Purpose: defines TLC configuration/update/debug commands, the `iwl_lq_cmd` link-quality command, firmware rate index constants, and a large set of bit masks for legacy/v1 and newer v2/v3 `rate_n_flags` encodings.
- Important symbols: TLC config variants (`iwl_tlc_config_cmd_v3/v4/v5/current`), `iwl_tlc_update_notif`, `iwl_dhc_tlc_cmd`, rate-format masks such as `RATE_MCS_MOD_TYPE_*`, `RATE_MCS_CHAN_WIDTH_*`, antenna/STBC/LDPC/BF/GI/LTF bits, `iwl_lq_cmd`, and inline converters `iwl_v3_rate_from_v2_v3` / `iwl_v3_rate_to_v2_v3`.
- Dependencies: includes `mac.h` for `AC_NUM` and related QoS/common wireless definitions, plus Linux bitfield helpers. `location.h` depends on this file for antenna mask constants.
- Integration role: this is shared infrastructure for both configuring firmware TX rate capabilities and decoding/reporting the current rate from firmware notifications. The inline converters bridge firmware generations that encode NSS bits differently.
- Risks/study notes: the rate bitfield section is dense and easy to misuse because there are two incompatible encoding families labeled “version 1” vs “version 2 and 3”. Many masks have similar names with `_V1` and non-`_V1` forms. `LQ_SS_STBC_ALLOWED_MSK` appears to shift by `LQ_SS_STBC_ALLOWED_MSK` instead of `POS`, which is suspicious and worth checking in users or upstream history.
