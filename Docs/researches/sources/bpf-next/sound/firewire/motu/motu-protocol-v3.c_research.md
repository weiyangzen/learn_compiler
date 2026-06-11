# Research: sources/bpf-next/sound/firewire/motu/motu-protocol-v3.c

Source group: `group-004217-80e9bb9ff7fd`
Grouped report: `Docs/researches/groups/group-004217-80e9bb9ff7fd_research.md`

## `sources/bpf-next/sound/firewire/motu/motu-protocol-v3.c`
- Purpose: Protocol v3 support for later MOTU models, including asynchronous wait for clock-change completion and optical-interface-A/B aware source/format decoding.
- Important symbols: `V3_CLOCK_STATUS_OFFSET`, `V3_OPT_IFACE_MODE_OFFSET`, `V3_MSG_FLAG_CLK_CHANGED`, `V3_CLK_WAIT_MSEC`; `snd_motu_protocol_v3_set_clock_rate()` clears fetch mode, writes rate index, then waits on `motu->hwdep_wait` for async message; `detect_packet_formats_with_opt_ifaces()` expands chunks per enabled optical port/mode.
- Dependencies: Transaction layer, wait queues, async message state `motu->msg`, and spec identity checks for which devices have configurable optical interfaces.
- Integration role: Connects register writes with asynchronous completion notifications from `motu-transaction.c`; spec declarations encode MIDI-quadlet placement and DSP command/register parser choice.
- Risks: Clock-rate changes can block up to 4 s and fail with `-ETIMEDOUT`; `switch_fetching_mode()` returns `0` instead of propagating read failure when initial register read fails; format logic is gated by explicit spec pointer comparisons.
- Study notes: Hybrid vs FireWire-only 828mk3 differ in `rx_fixed_pcm_chunks`, documenting transport-visible dummy chunks at higher rates.
