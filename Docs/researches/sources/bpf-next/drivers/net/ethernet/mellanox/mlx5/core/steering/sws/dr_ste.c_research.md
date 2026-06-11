# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/sws/dr_ste.c

Source group: `group-002574-c6570241bf17`
Grouped report: `Docs/researches/groups/group-002574-c6570241bf17_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/sws/dr_ste.c`
**Purpose.** Supplies STE-generic utilities: hash/index computation, table allocation/free, STE replacement/removal, match-parameter decoding, pre-checks, builder wrappers, and context-version dispatch.

**Important symbols/configuration.** `struct dr_hw_ste_format` models the logical control/tag/mask layout. `mlx5dr_ste_calc_hash_index()` hashes only tag bytes selected by the table byte mask. `mlx5dr_ste_free()` removes an STE from a miss list, handling head-only, head-with-collision, and middle-entry cases differently and posting the required hardware updates. `mlx5dr_ste_build_pre_check()` rejects unsupported partial masks such as partial `source_port`, partial `source_eswitch_owner_vhca_id`, or IP fields without a full protocol discriminator. `mlx5dr_ste_copy_param()` decodes serialized match buffers into structured `mlx5dr_match_param`, optionally clearing consumed bytes. `mlx5dr_ste_build_ste_arr()` runs the selected builder list to produce the final STE byte array.

**Dependencies.** Depends on `dr_ste.h`, CRC32, `dr_types.h`, ICM pool helpers, send helpers, and per-generation `mlx5dr_ste_ctx` implementations (`v0/v1/v2/v3`).

**Integration role.** Central glue layer between high-level matcher/rule logic and hardware-generation-specific builders. Most other files call into this API rather than touching STE format details directly.

**Risks.** Many functions intentionally mutate masks/values to mark consumption; callers must understand that semantics. Free/removal logic mixes software list surgery with immediate hardware posts and refcount changes, so ordering bugs would be severe. Parameter copying from possibly short buffers uses a tail scratch buffer; that prevents overread but makes layout assumptions important.

**Study notes.** Separate the file mentally into three domains: table/STE lifecycle, match buffer decoding, and builder wrappers. The `mlx5dr_ste_ctx` indirection is the main abstraction boundary.
