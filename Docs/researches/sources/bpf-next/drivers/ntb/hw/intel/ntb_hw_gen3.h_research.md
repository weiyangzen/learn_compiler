# Research: sources/bpf-next/drivers/ntb/hw/intel/ntb_hw_gen3.h

Source group: `group-002928-d56f44fbeb7c`
Grouped report: `Docs/researches/groups/group-002928-d56f44fbeb7c_research.md`

## `sources/bpf-next/drivers/ntb/hw/intel/ntb_hw_gen3.h`
Gen3 register definitions, constants, inline doorbell accessors, and exported Gen3-specific function prototypes.

- Maps Gen3 config/MMIO offsets for inbound/outbound translation windows, interrupt status/mask, scratchpads, doorbells, and peer-visible BAR bases.
- Defines Gen3 resource counts and IRQ geometry: `GEN3_DB_COUNT=32`, link bit at 32, `GEN3_DB_MSIX_VECTOR_COUNT=33`, shift `1`, total shift `33`, and `GEN3_SPAD_COUNT=16`.
- `gen3_db_ioread`/`gen3_db_iowrite` switch doorbell access to 64-bit MMIO, unlike Gen1’s 16-bit accessors.
- Exposes the Gen3 ops table `intel_ntb3_ops` and helper entry points such as `gen3_init_dev`, `intel_ntb3_link_enable`, and Gen3-specific DB operations.
- Integration role: parameterizes the common Intel core for Skylake-class B2B-only hardware.
- Study note: this header is small but important because it marks the semantic jump from legacy doorbell registers to indexed doorbell windows.
