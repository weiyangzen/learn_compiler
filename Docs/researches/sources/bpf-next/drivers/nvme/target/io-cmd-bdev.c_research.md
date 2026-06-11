# Research: sources/bpf-next/drivers/nvme/target/io-cmd-bdev.c

Source group: `group-002936-0a7358c354d9`
Grouped report: `Docs/researches/groups/group-002936-0a7358c354d9_research.md`

## `sources/bpf-next/drivers/nvme/target/io-cmd-bdev.c`
- Purpose: block-device-backed namespace I/O backend.
- Important symbols/config:
  - Namespace setup: `nvmet_bdev_ns_enable/disable/revalidate`, integrity enable helper, ZNS enable handoff.
  - Identify helpers: `nvmet_bdev_set_limits`, `nvmet_bdev_set_nvm_limits`.
  - I/O execution: `nvmet_bdev_execute_rw`, `nvmet_bdev_execute_flush`, `nvmet_bdev_execute_dsm`, `nvmet_bdev_execute_write_zeroes`.
  - Status mapping: `blk_to_nvme_status`.
- Dependencies:
  - Block layer BIO APIs, discard/zeroout helpers, optional block integrity, zoned block support.
- Integration role:
  - Selected by `core.c` for regular namespaces backed by block devices.
  - Converts NVMe command semantics into BIO/block-layer operations and completion mapping.
- Risks:
  - BIO chaining plus optional integrity payload assembly is subtle, especially for partial mappings and error unwinding.
  - Status conversion is lossy by design: multiple block errors collapse into a smaller NVMe status set.
  - Zoned devices alter namespace CSI and backend behavior.
- Study notes:
  - Read `nvmet_bdev_execute_rw` alongside `blk_to_nvme_status`; they define most data-path behavior.
  - Integrity metadata is only active when controller PI support and namespace PI capability align.
