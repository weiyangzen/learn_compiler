# Research: sources/bpf-next/drivers/accel/habanalabs/common/security.h

Source group: `group-000981-d5d2b372ef05`
Grouped report: `Docs/researches/groups/group-000981-d5d2b372ef05_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/common/security.h`
- Purpose: header for the common security/protection-bit subsystem and the special-block iterator ABI.
- Important symbols/config: register offsets/masks (`HL_GLBL_ERR_*`), `struct hl_special_block_info`, `struct hl_automated_pb_cfg`, `struct hl_special_blocks_cfg`, `struct hl_skip_blocks_cfg`, `struct iterate_special_ctx`, and declarations for `hl_iterate_special_blocks()` and `hl_check_for_glbl_errors()`.
- Dependencies: intended to pair with ASIC-generated protbits metadata and the implementations in `security.c`.
- Integration role: defines the data contract by which ASIC code describes security-relevant block topology, exclusions, and per-block protection programming.
- Study notes: `hl_special_block_info` is central; it encodes address synthesis across `major/minor/sub_minor` dimensions, and the comments provide the intended naming/topology model.
