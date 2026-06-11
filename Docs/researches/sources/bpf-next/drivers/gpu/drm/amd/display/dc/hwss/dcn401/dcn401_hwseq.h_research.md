# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn401/dcn401_hwseq.h

Source group: `group-001430-beb7b74d5f37`
Grouped report: `Docs/researches/groups/group-001430-beb7b74d5f37_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn401/dcn401_hwseq.h`
- Purpose: public declaration surface for DCN4.01 hwseq code plus a few local enums/structs used by power-state logic.
- Important symbols/configuration: exports nearly every direct and sequence entrypoint implemented in `dcn401_hwseq.c`, including stream/timing enable, ODM updates, bandwidth control, plane atomic sequencing, writeback sequencing, GSL setup, MALL programming, recovery verification, and DMUB hardware locking. Defines `enum ips_ono_state` and `struct ips_ono_region_state`.
- Dependencies: includes core DC types (`core_types.h`, `dc.h`, `dc_stream.h`) and sequencing internals (`hw_sequencer_private.h`, `hwss/hw_sequencer.h`, `dcn401_dccg.h`), so it sits at the boundary between generic display core code and DCN4.01-specific back-end logic.
- Integration role: central contract consumed by the DCN4.01 init file and likely by neighboring implementation units; it exposes both runtime operations and sequence-builder helpers that populate `hw_sequencer_funcs` / `hwseq_private_funcs`.
- Risks: the header is large and tightly mirrors implementation details, so API drift is a maintenance hazard. Several declarations expose sequencing internals directly, increasing coupling between generation-specific code and generic HWSS infrastructure.
- Study notes: use this as an index into `dcn401_hwseq.c`; functions are grouped loosely by lifecycle, bandwidth, plane sequencing, and recovery.
