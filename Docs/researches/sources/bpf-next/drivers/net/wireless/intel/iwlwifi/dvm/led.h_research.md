# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/dvm/led.h

Source group: `group-002802-4dde6172ced6`
Grouped report: `Docs/researches/groups/group-002802-4dde6172ced6_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/dvm/led.h`

Purpose: minimal LED public header for DVM, exporting constants and init/exit/enable hooks with `CONFIG_IWLWIFI_LEDS` stubs.

Important symbols/configuration:
- `IWL_LED_SOLID`, `IWL_DEF_LED_INTRVL`, `IWL_LED_ACTIVITY`, `IWL_LED_LINK`.
- Real declarations when LEDs are enabled; no-op inline fallbacks otherwise.

Dependencies:
- Forward-declares `struct iwl_priv`; actual command struct definitions come from other headers.

Integration role:
- Lets the rest of DVM call LED hooks unconditionally without `#ifdef` noise.
- `dev.h` includes it so `struct iwl_priv` can embed `led_classdev` fields under `CONFIG_IWLWIFI_LEDS`.

Risks:
- Small header, but constants here must stay aligned with firmware command expectations used in `led.c`.

Study notes:
- This is mostly compile-time plumbing; behavior lives in `led.c`.
