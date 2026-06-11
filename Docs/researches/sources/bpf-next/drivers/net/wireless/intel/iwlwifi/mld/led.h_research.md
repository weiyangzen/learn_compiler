# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/led.h

Source group: `group-002811-2a0d593c5cb4`
Grouped report: `Docs/researches/groups/group-002811-2a0d593c5cb4_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/led.h`
Compile-time wrapper for LED support. When `CONFIG_IWLWIFI_LEDS` is disabled, all LED hooks become no-ops, which lets firmware startup code call them unconditionally without scattering `#ifdef`s. Integration note: this file is purely interface/feature-gating, not policy.
