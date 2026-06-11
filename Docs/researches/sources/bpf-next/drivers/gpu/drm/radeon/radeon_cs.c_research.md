# Research: sources/bpf-next/drivers/gpu/drm/radeon/radeon_cs.c

Source group: `group-001788-df463c3424f9`
Grouped report: `Docs/researches/groups/group-001788-df463c3424f9_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/radeon_cs.c`
Purpose: Radeon command submission parser/validator/scheduler. It ingests userspace CS chunks, resolves relocations/BOs, validates memory placement, fills IBs, updates VM mappings when needed, synchronizes with existing reservations, and submits work to the chosen ring.

Important symbols/configuration:
- Priority bucketing: `RADEON_CS_MAX_PRIORITY`, `struct radeon_cs_buckets`, and helpers perform stable O(n) relocation ordering.
- Reloc validation: `radeon_cs_parser_relocs()` resolves GEM handles, computes priorities, sets allowed/preferred domains, handles UVD/AGP special cases, userptr restrictions, and dma-buf VRAM restrictions.
- Ring selection: `radeon_cs_get_ring()` maps userspace ring IDs plus priority to hardware ring indices.
- Parser setup/teardown: `radeon_cs_parser_init()` parses chunk headers/data from userspace; `radeon_cs_parser_fini()` adds fences on success and frees all parser-owned allocations.
- Submission paths: `radeon_cs_ib_fill()`, `radeon_cs_ib_chunk()` for non-VM, `radeon_cs_ib_vm_chunk()` plus `radeon_bo_vm_update_pte()` for VM-backed submission.
- Public ioctl: `radeon_cs_ioctl()` serializes against reset/exclusive state, runs the full parse/validate/submit path, then maps deadlock to GPU reset retry behavior.
- Packet utilities: `radeon_cs_packet_parse()`, `radeon_cs_packet_next_is_pkt3_nop()`, `radeon_cs_packet_next_reloc()`, `radeon_cs_dump_packet()` support low-level IB parsing.

Dependencies:
- DRM GEM/file APIs, TTM/BO reservation flow, dma-resv fencing, Radeon VM helpers, ring parsers/schedulers, reset logic, tracing.
- Userspace ABI structs come from `drm/radeon_drm.h`.
- Uses `copy_from_user()` throughout; some chunks are intentionally left in userspace until later (`CONST_IB`, non-AGP `IB`).

Integration role:
- This is the central KMS/DRM CS ABI implementation. It translates userspace command streams into validated IB submissions compatible with Radeon BO placement, sync, and VM rules.

Risks:
- Many early returns in reloc parsing occur after acquiring GEM references; cleanup relies on the outer parser teardown being reached.
- Domain validation is strict and security-sensitive; mistakes here can become memory placement or synchronization bugs.
- VM and non-VM paths diverge substantially, especially for ring support and const-IB handling.
- Packet parsing assumes relocation records are 4 dwords and depends on NOP packet conventions.

Study notes:
- The control flow is: `parser_init` -> `ib_fill` -> `parser_relocs` -> trace -> non-VM or VM submit -> `parser_fini`.
- The stable bucket sort matters because relocation order carries usage locality information.
- The successful teardown path intentionally reorders validated BOs by size before fence attachment to bias later eviction behavior.
