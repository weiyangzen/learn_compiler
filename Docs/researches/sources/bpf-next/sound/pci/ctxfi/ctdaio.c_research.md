# Research: sources/bpf-next/sound/pci/ctxfi/ctdaio.c

Source group: `group-004242-3e0779cc71dc`
Grouped report: `Docs/researches/groups/group-004242-3e0779cc71dc_research.md`

## `sources/bpf-next/sound/pci/ctxfi/ctdaio.c`
Purpose: implements DAIO resource management for digital audio inputs/outputs, including DAO SPDIF transmitters, DAI sample-rate trackers, and the input-mapper list used to connect graph outputs to physical outputs. Key symbols: chip-specific DAIO index tables `idx_20k1` / `idx_20k2`; `dao_set_left/right_input()` build imapper chains from a source `rsc` into DAIO slots; `dai_*` functions program SRT control blocks; `daio_mgr_create()` initializes enable/disable control and seeds an initial mapper entry. Dependencies/integration: uses generic `rsc` managers, `cthardware` callbacks for register programming, and `ctimap` list helpers for mapper management; consumed by ATC when wiring default outputs/inputs and SPDIF passthrough. Risks/study notes: DAIO type ownership is enforced as a bitset, so only one client can hold each endpoint; mapper list maintenance is subtle, especially the special “init” mapper reinserted when the list becomes empty; device-index selection differs sharply between 20k1 and 20k2 and is model-sensitive.
