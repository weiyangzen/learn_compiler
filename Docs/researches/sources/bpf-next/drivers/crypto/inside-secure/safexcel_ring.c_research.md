# Research: sources/bpf-next/drivers/crypto/inside-secure/safexcel_ring.c

Source group: `group-001238-af0a61e054e1`
Grouped report: `Docs/researches/groups/group-001238-af0a61e054e1_research.md`

## `sources/bpf-next/drivers/crypto/inside-secure/safexcel_ring.c`
Purpose: low-level descriptor-ring management for Safexcel command/result DMA rings.

Important symbols/configuration:
- `safexcel_init_ring_descriptors()`: allocates coherent memory for command rings, shadow token storage, and result rings; pre-populates command descriptors with shadow-token physical addresses.
- `safexcel_select_ring()`: simple round-robin ring chooser using `atomic_inc_return`.
- `safexcel_ring_next_cwptr()`, `safexcel_ring_next_rwptr()`, `safexcel_ring_next_rptr()`: advance producer/consumer pointers with wraparound and full/empty checks.
- `safexcel_ring_rollback_wptr()`: backs out partially built command/result chains.
- `safexcel_add_cdesc()` and `safexcel_add_rdesc()`: initialize hardware descriptor fields, including mandatory packet length, context pointer, default error assumptions, and token/result metadata.

Dependencies:
- DMA-coherent allocation, spinlock-friendly ring usage, and descriptor layout definitions from `safexcel.h`.

Integration role:
- Shared infrastructure used by both cipher and hash drivers to build hardware work queues.
- Encodes the descriptor ABI expected by the EIP197 firmware/hardware.

Risks:
- Ring full/empty detection depends on pointer arithmetic and offset correctness.
- `packet_length` is forced to `1` for empty input due to hardware hang behavior; callers must preserve that contract.
- Shadow-token pointer setup is one-time; any later overwrite assumptions would break descriptor/token pairing.

Study notes:
- This file is the best place to understand physical ring layout before studying request code in `safexcel_cipher.c` or `safexcel_hash.c`.
- `add_cdesc()` and `add_rdesc()` are the canonical descriptor constructors.
