# Research: sources/bpf-next/drivers/net/fddi/defza.h

Source group: `group-002677-130f9b68627c`
Grouped report: `Docs/researches/groups/group-002677-130f9b68627c_research.md`

## `sources/bpf-next/drivers/net/fddi/defza.h`
- Purpose: MMIO/ring/command ABI definition header for the DEFZA driver, covering register blocks, interrupt/state bits, descriptor ownership, command buffers, packet headers, and private driver state.
- Important symbols/config: register offsets and masks (`FZA_REG_*`, `FZA_EVENT_*`, `FZA_STATUS_*`, `FZA_MASK_*`, `FZA_CONTROL_*`), ring entry structs (`fza_ring_cmd`, `fza_ring_uns`, `fza_ring_rmc_tx`, `fza_ring_hst_rx`, `fza_ring_smt`), command payload structs (`fza_cmd_init`, `fza_cmd_cam`, `fza_cmd_param`, `fza_cmd_modprom`, `fza_cmd_status`), PRH constants (`FZA_PRH*`), and compile-time checks for `FZA_RING_RX_SIZE`/`FZA_RING_TX_MODE`.
- Dependencies: kernel FDDI header types, spinlocks, timers, MMIO annotations, and net stack structures used by `struct fza_private`.
- Integration role: `struct fza_private` mirrors the full software-facing board state, including mapped rings, DMA-backed RX buffers, firmware defaults, interrupt/waitqueue/timer state, and net statistics; `defza.c` is almost entirely a consumer of these layouts and constants.
- ABI-sensitive details: ownership semantics differ between generic rings and the RMC TX ring; host RX addresses are stored shifted in descriptor fields; `struct fza_fddihdr` models the wire buffer with preamble and start delimiter included, which is why RX/TX code adjusts by fixed byte counts.
- Risks: correctness depends on these structs matching firmware/MMIO layout exactly; the header relies on fixed-width fields and manual pad arrays rather than explicit packing for most MMIO/ring structs; masking policy in `FZA_MASK_NORMAL` intentionally excludes parity/NXM/DLU events, so catastrophic hardware conditions are not part of the normal interrupt service path.
- Study notes: understand the ownership bits and `FZA_RING_PBC_MASK` first, then the INIT/PARAM command structs; those definitions explain nearly all of the driver’s control flow.
