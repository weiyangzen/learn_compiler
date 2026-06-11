# Research: sources/bpf-next/sound/firewire/motu/motu-protocol-v2.c

Source group: `group-004217-80e9bb9ff7fd`
Grouped report: `Docs/researches/groups/group-004217-80e9bb9ff7fd_research.md`

## `sources/bpf-next/sound/firewire/motu/motu-protocol-v2.c`
- Purpose: Protocol v2 support for `828mk2`, `896HD`, `Traveler`, `UltraLite`, `8pre`; handles indexed clock fields, optical interface config, model-specific fetch-mode quirks, and runtime packet-format derivation.
- Important symbols: `V2_CLOCK_STATUS_OFFSET`, `V2_IN_OUT_CONF_OFFSET`; `get_clock_rate()`, `get_clock_source()`, `switch_fetching_mode_cyclone()/spartan()`, `snd_motu_protocol_v2_cache_packet_formats()`. Spec tables carry MIDI-quadlet and DSP flags.
- Dependencies: Same transaction layer as v1 plus `snd_motu_clock_rates[]` indexing and spec flag checks.
- Integration role: Supplies v2-specific behavior hidden behind common protocol inline wrappers; also declares per-model ABI-relevant fixed chunk baselines and capability flags.
- Risks: In `get_clock_source()`, the SPDIF optical/coax decision appears to inspect `data` instead of the newly read optical-config register, which is suspicious; fetch-mode semantics differ by FPGA family and external-clock/rate combination.
- Study notes: `8pre` is special: two optical interfaces and asymmetric fixed rx/tx chunk counts; chunk growth at higher rates can be 4 or 8 depending on interface count.
