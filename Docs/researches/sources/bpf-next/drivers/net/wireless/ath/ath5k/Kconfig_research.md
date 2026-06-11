# Research: sources/bpf-next/drivers/net/wireless/ath/ath5k/Kconfig

Source group: `group-002745-93b4d31b5abd`
Grouped report: `Docs/researches/groups/group-002745-93b4d31b5abd_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath5k/Kconfig`
Purpose: Kconfig entrypoint for the ath5k driver and its optional debug/tracing/bus/testing features.

Important symbols/configuration:
- `ATH5K`: main tristate driver, depends on `(PCI || ATH25) && MAC80211`, selects `ATH_COMMON`, LED integration, and bus-specific suboptions.
- `ATH5K_DEBUG`: enables debugfs-oriented debugging support.
- `ATH5K_TRACER`: tracepoint support, gated by `EVENT_TRACING`.
- `ATH5K_AHB` and `ATH5K_PCI`: split bus backends depending on platform family.
- `ATH5K_TEST_CHANNELS`: enables non-standard channels, gated by `CFG80211_CERTIFICATION_ONUS`.

Dependencies:
- Relies on kernel config symbols for bus/platform, mac80211, LEDS, tracing, and certification mode.

Integration role:
- Determines which source files in the ath5k build are included and whether debug/tracing/testing paths are compiled.

Risks:
- `ATH5K_TEST_CHANNELS` explicitly weakens regulatory conservatism for research use.
- Bus backend selection is mutually shaped by `ATH25`; wrong config can exclude needed platform support.

Study notes:
- Read alongside the Makefile to map config symbols to compiled objects.
