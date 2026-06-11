# Research: sources/bpf-next/sound/pci/cs5535audio/cs5535audio_olpc.c

Source group: `group-004242-3e0779cc71dc`
Grouped report: `Docs/researches/groups/group-004242-3e0779cc71dc_research.md`

## `sources/bpf-next/sound/pci/cs5535audio/cs5535audio_olpc.c`
Purpose: OLPC XO-1 board-specific audio behavior layered on top of the generic CS5535 AC’97 driver. Key symbols: `olpc_analog_input()` toggles AD1888 high-pass filter plus GPIO-based analog-input routing; `olpc_mic_bias()` repurposes `V_REFOUT` as mic-bias control; mixer kcontrols `"DC Mode Enable"` and `"MIC Bias Enable"` replace stock AD1888 controls; `olpc_prequirks()`/`olpc_quirks()`/`olpc_quirks_cleanup()` manage board detection and control registration. Dependencies/integration: uses `machine_is_olpc()`, OLPC GPIO identifiers, and the AC’97 codec/control API; called from the generic probe/mixer/open/close flow via inline hooks in `cs5535audio.h`. Risks/study notes: GPIO API used here is the legacy integer GPIO interface; cleanup assumes a single requested GPIO; the control replacement depends on exact mixer element names existing.
