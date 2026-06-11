# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/cfg/rf-jf.c

Source group: `group-002800-d4a7ac558300`
Grouped report: `Docs/researches/groups/group-002800-d4a7ac558300_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/cfg/rf-jf.c`
- Purpose: RF capability table and firmware declarations for JF-family Wi-Fi 5/early Wi-Fi 6-adjacent radios.
- Important symbols/configuration: API fixed at 77, firmware prefixes for QU/QUZ/SO, DCCM/DCCM2 sizes, thermal throttling params `iwl_jf_tt_params`, capability macro `IWL_DEVICE_JF`, and RF variants `iwl_rf_jf` / `iwl_rf_jf_80mhz`.
- Dependencies/integration: depends on `iwl-config.h`; comments note some fields are ignored when firmware offload is present, which is a runtime integration nuance.
- Risks/study notes: this table combines thermal policy and RF capability, unlike some newer RF-only files. The “ignored if not with Pu/Th MAC firmware” comment means some configuration fields are declarative but not universally effective.
