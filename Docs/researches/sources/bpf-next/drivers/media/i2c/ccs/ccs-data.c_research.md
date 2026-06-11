# Research: sources/bpf-next/drivers/media/i2c/ccs/ccs-data.c

Source group: `group-002132-967440d3089d`
Grouped report: `Docs/researches/groups/group-002132-967440d3089d_research.md`

## `sources/bpf-next/drivers/media/i2c/ccs/ccs-data.c`
- Two-pass parser for CCS static-data binaries. First pass validates structure and computes backing-store size; second pass allocates one contiguous `kvzalloc()` block and builds pointer-rich in-memory objects inside it.
- Important helpers: `ccs_data_parse_length_specifier()` decodes compact payload lengths; `ccs_data_block_parse_header()` walks top-level blocks; `ccs_data_parse_regs/rules/ffd/pdaf/license/end()` decode each payload class; `bin_alloc/bin_reserve/bin_backing_alloc` manage the packed backing arena.
- Dependencies: uses the binary layouts from `ccs-data-defs.h`, fills the public structures from `ccs-data.h`, and logs through `struct device`.
- Integration role: `ccs_probe()` loads `.fw` files, parses them with `ccs_data_parse()`, then later replays parsed manufacturer registers and overlays parsed read-only registers during normal register access.
- Validation behavior is mostly structural: bounds checks are thorough, rule ordering is enforced (`IF` must appear before rule payloads), but unknown block IDs are only logged and skipped.
- Risks/study notes: CRC bytes in the end block are not validated, only length/presence; PDAF parsing rejects `block_type_id >= num_block_descs` within each group, which may be stricter than the apparent “type space” semantics; parser behavior is intentionally format-version-locked to `CCS_STATIC_DATA_VERSION == 0`.
